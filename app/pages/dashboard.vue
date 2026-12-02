<template>
  <div class="flex flex-col lg:flex-row min-h-screen bg-white dark:bg-neutral-950 text-neutral-900 dark:text-white mesh-bg">
    <AppSidebar />

    <!-- Main Content -->
    <main class="flex-1 p-6 lg:p-12 overflow-y-auto lg:ml-72 h-screen">
      <header class="flex flex-col md:flex-row md:items-center justify-between gap-8 mb-16">
        <div>
          <h1 class="text-4xl font-black text-neutral-900 dark:text-white mb-3">{{ t('dashboard.title') }}</h1>
          <p class="text-neutral-500 font-medium">{{ t('dashboard.subtitle') }}</p>
        </div>
        <UButton size="xl" icon="i-heroicons-plus-circle" class="bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 font-bold px-8 rounded-xl hover:scale-105 transition-transform" @click="openAddModal">
          {{ t('dashboard.monitor_node') }}
        </UButton>
      </header>

      <!-- Stats Grid -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-6 mb-16">
        <div v-for="(stat, index) in summaryStats" :key="stat.label" class="p-6 rounded-[24px] bg-white dark:bg-white/5 border border-neutral-200/50 dark:border-white/5 hover:border-primary-500/30 transition-all cursor-default flex items-center gap-5 group">
          <div :class="[
            'w-14 h-14 rounded-2xl flex items-center justify-center transition-colors',
            index === 0 ? 'bg-primary-50 dark:bg-primary-950/30 text-primary-600 dark:text-primary-400' :
            index === 1 ? 'bg-green-50 dark:bg-green-950/20 text-green-600 dark:text-green-400' :
            index === 2 ? (stat.value > 0 ? 'bg-yellow-50 dark:bg-yellow-950/20 text-yellow-600 dark:text-yellow-400' : 'bg-neutral-50 dark:bg-neutral-900 text-neutral-400') :
            (stat.value > 0 ? 'bg-red-50 dark:bg-red-950/20 text-red-600 dark:text-red-400' : 'bg-neutral-50 dark:bg-neutral-900 text-neutral-400')
          ]">
            <UIcon :name="stat.icon" class="w-7 h-7" />
          </div>
          <div class="flex flex-col">
            <div class="text-neutral-400 text-[10px] font-bold uppercase tracking-widest mb-1">{{ stat.label }}</div>
            <div class="text-3xl font-semibold text-neutral-900 dark:text-white leading-none tabular-nums group-hover:scale-105 transition-transform origin-left">
              <AnimatedNumber :value="stat.value" :precision="0" :durationMs="600" />
            </div>
          </div>
        </div>
      </div>

      <div class="flex flex-col md:flex-row gap-4 mb-12 items-stretch h-auto md:h-12">
        <UInput 
          v-model="searchQuery" 
          :placeholder="$t('dashboard.filter_placeholder')" 
          icon="i-heroicons-magnifying-glass" 
          size="xl" 
          class="flex-1"
          :ui="{
            base: 'h-full rounded-xl dark:bg-white/5 border-neutral-200 dark:border-white/10'
          }"
        />
        <div class="relative w-full md:w-64 h-full">
          <select 
            v-model="filterStatus" 
            @change="handleStatusChange"
            class="w-full h-full pl-5 pr-10 rounded-xl border border-neutral-200 dark:border-white/10 bg-white dark:bg-white/5 text-neutral-900 dark:text-white focus:ring-2 focus:ring-primary-500 outline-none appearance-none cursor-pointer text-sm font-medium"
          >
            <option value="">{{ t('dashboard.all_statuses') }}</option>
            <option value="up">{{ t('dashboard.online_only') }}</option>
            <option value="down">{{ t('dashboard.offline_only') }}</option>
            <option value="slow">{{ t('dashboard.warning_only') }}</option>
          </select>
          <UIcon name="i-heroicons-funnel" class="absolute right-4 top-1/2 -translate-y-1/2 pointer-events-none text-neutral-400" />
        </div>
      </div>

      <!-- Websites Cards -->
      <BaseLoader :show="showSitesLoader || isDeleting" />
      
      <div v-if="!isLoading && websites.length === 0" class="flex flex-col items-center justify-center py-24 px-6 rounded-3xl bg-neutral-50 dark:bg-white/2 border border-dashed border-neutral-200 dark:border-white/10 text-center">
        <div class="w-20 h-20 rounded-full bg-primary-500/10 flex items-center justify-center mb-6">
          <UIcon name="i-heroicons-globe-alt" class="w-10 h-10 text-primary-500" />
        </div>
        <h3 class="text-2xl font-black text-neutral-900 dark:text-white mb-3">
          {{ t('dashboard.empty_state_title') }}
        </h3>
        <p class="text-neutral-500 font-medium max-w-sm mb-8 leading-relaxed">
          {{ t('dashboard.empty_state_desc') }}
        </p>
        <UButton
          size="xl"
          icon="i-heroicons-plus-circle"
          color="primary"
          class="font-black px-10 rounded-2xl shadow-lg shadow-primary-500/20 hover:scale-105 transition-transform"
          @click="openAddModal"
        >
          {{ t('dashboard.monitor_node') }}
        </UButton>
      </div>

      <SiteBulkIntervalBar
        v-if="!(!isLoading && websites.length === 0)"
        v-model="selectedSiteIds"
        :sites="filteredWebsites"
        @applied="loadSites"
      />

      <div v-if="!(!isLoading && websites.length === 0)" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <div 
          v-for="website in filteredWebsites" 
          :key="website.id" 
          class="group p-6 rounded-2xl bg-white dark:bg-white/5 border border-neutral-200 dark:border-white/10 hover:border-primary-500/50 hover:shadow-xl transition-all duration-300 flex flex-col relative"
          :class="[
            { 'opacity-70 border-dashed border-neutral-300 dark:border-white/5 bg-neutral-50/50 dark:bg-neutral-900/10 grayscale-[0.3]': !(website.configurations?.length || website.checks?.length) },
            { 'ring-2 ring-primary-500 border-primary-500/60': isSiteSelected(website.id) },
          ]"
        >
          <div class="flex flex-col sm:flex-row sm:justify-between sm:items-start gap-3 mb-6">
            <div class="flex flex-col gap-1 min-w-0 flex-1">
              <div class="flex items-center gap-2 min-w-0">
                <UCheckbox
                  :model-value="isSiteSelected(website.id)"
                  :aria-label="website.name"
                  class="cursor-pointer shrink-0"
                  @update:model-value="toggleSiteSelection(website.id)"
                />
                <h3 class="text-lg font-semibold text-neutral-900 dark:text-white group-hover:text-primary-600 transition-colors truncate">
                  {{ website.name || t('dashboard.unnamed_node') }}
                </h3>
              </div>
              <div class="flex items-center gap-1.5 flex-wrap">
                <a 
                  v-if="website.url"
                  :href="website.url" 
                  target="_blank" 
                  class="text-neutral-500 text-[11px] font-medium hover:text-primary-500 transition-colors flex items-center gap-1 max-w-full min-w-0 cursor-pointer"
                >
                  <UIcon name="i-heroicons-globe-alt" class="w-3.5 h-3.5" />
                  <span class="truncate">{{ website.url.replace(/^https?:\/\//, '') }}</span>
                </a>
                <span v-else class="text-neutral-400 text-[11px] italic font-normal">{{ t('dashboard.no_url') }}</span>
                
                <template v-if="website.url">
                  <span class="text-neutral-300 dark:text-neutral-700">·</span>
                  <button
                    class="text-neutral-400 hover:text-primary-500 transition-all cursor-pointer p-0.5"
                    @click.stop="copyToClipboard(website.url)"
                  >
                    <UIcon name="i-heroicons-clipboard-document" class="w-3 h-3" />
                  </button>
                </template>
              </div>
            </div>
            <div :class="[
              'px-2.5 py-1 rounded-lg text-[10px] font-bold uppercase flex items-center gap-2 border transition-all duration-300',
              getStatusClasses(website.status)
            ]" class="shrink-0 self-start">
              <div v-if="website.status === 'Online'" class="w-1.5 h-1.5 rounded-full bg-current pulse-neon shadow-[0_0_8px_rgba(34,197,94,0.5)]"></div>
              <div v-else-if="website.status === 'Offline'" class="w-1.5 h-1.5 rounded-full bg-current opacity-70"></div>
              <div v-else-if="website.status === 'Pending'" class="w-1.5 h-1.5 rounded-full bg-neutral-400 shadow-[0_0_4px_rgba(163,163,163,0.5)]"></div>
              <div v-else class="w-1.5 h-1.5 rounded-full bg-current pulse-neon shadow-[0_0_8px_rgba(234,179,8,0.5)]"></div>
              {{ website.status }}
            </div>
          </div>
          
          <!-- Project Badge -->
          <div v-if="website.project" class="mb-4">
            <span class="inline-flex items-center gap-1.5 px-2 py-0.5 rounded-md bg-primary-500/10 text-primary-500 text-[10px] font-black uppercase tracking-wider border border-primary-500/20">
              <UIcon name="i-heroicons-folder" class="w-3 h-3" />
              {{ website.project.name }}
            </span>
          </div>
          <!-- Monitoring Badges Section -->
          <div v-if="(website.configurations?.length || website.checks?.length)" class="flex flex-wrap gap-1.5 mb-6 min-h-5.5">
            <UBadge 
              v-for="config in (website.configurations || website.checks)" 
              :key="config.id"
              size="sm"
              variant="subtle"
              :class="[
                'font-bold text-[9px] uppercase tracking-wider px-2 py-0.5 rounded-md border inline-flex items-center',
                getBadgeClass(config.check_type?.slug || config.type?.slug)
              ]"
            >
              <UIcon 
                :name="getBadgeIcon(config.check_type?.slug || config.type?.slug)" 
                class="mr-1 text-[10px]"
              />
              {{ config.check_type?.name || config.type?.name }}
            </UBadge>
          </div>
          <div v-else class="mb-6 p-2 rounded-lg bg-amber-500/5 border border-amber-500/10 flex items-center gap-2">
            <UIcon name="i-heroicons-exclamation-triangle" class="text-amber-500 w-4 h-4 shrink-0" />
            <div class="text-[9px] font-bold text-amber-600/80 leading-tight">
              {{ t('sites.card_no_monitoring') }}
            </div>
          </div>

          <!-- Infrastructure Details -->
          <div v-if="website.server_info || website.ssl_info" class="mb-6 flex flex-col gap-2.5">
            <!-- Server Info -->
            <div v-if="website.server_info" class="flex items-center gap-2 text-[11px] font-medium text-neutral-500 dark:text-neutral-400 bg-neutral-50 dark:bg-white/2 p-2 rounded-xl border border-neutral-100 dark:border-white/5">
              <UIcon name="i-heroicons-server" class="w-3.5 h-3.5 text-neutral-400" />
              <span class="font-mono text-[10px]">{{ website.server_info.ip }}</span>
              <span v-if="website.server_info.country_code" class="flex items-center gap-2">
                <span class="opacity-30">|</span>
                <span>{{ website.server_info.country_code }}</span>
              </span>
              <span v-if="website.server_info.isp" class="flex items-center gap-2 overflow-hidden">
                <span class="opacity-30">|</span>
                <span class="truncate">{{ website.server_info.isp }}</span>
              </span>
            </div>
            
            <!-- SSL Info -->
            <div v-if="website.ssl_info" class="flex items-center gap-2 text-[11px] font-bold px-1">
              <UIcon 
                :name="website.ssl_info.days_remaining < 7 ? 'i-heroicons-exclamation-triangle' : 'i-heroicons-shield-check'" 
                :class="website.ssl_info.days_remaining < 7 ? 'text-red-500 animate-pulse' : 'text-emerald-500'" 
                class="w-4 h-4"
              />
              <span :class="website.ssl_info.days_remaining < 7 ? 'text-red-500' : 'text-emerald-500'">
                {{ t('dashboard.ssl_days', { days: website.ssl_info.days_remaining }) }}
              </span>
            </div>

            <!-- Ping Info -->
            <div v-if="website.ping_info" class="flex items-center gap-2 text-[11px] font-medium px-1">
              <UIcon name="i-heroicons-signal" class="w-3.5 h-3.5" :class="website.ping_info.status === 'up' ? 'text-emerald-500' : 'text-red-500'" />
              <span class="text-neutral-500 dark:text-neutral-400">
                {{ t('dashboard.ping') }}: 
                <span v-if="website.ping_info.status === 'up'" class="font-bold text-neutral-900 dark:text-white">
                  <AnimatedNumber :value="website.ping_info.latency" :precision="0" :durationMs="600" />ms
                </span>
                <span v-else class="font-bold text-red-500 uppercase text-[9px]">{{ t('dashboard.offline') }} / {{ t('dashboard.timeout') }}</span>
              </span>
            </div>
          </div>

          <!-- Stats Grid with Sparklines -->
          <div class="grid grid-cols-2 gap-4 py-4 border-y border-neutral-100 dark:border-white/5 mb-4 relative overflow-hidden group/stats">
            <!-- Background Sparkline for visual depth -->
            <div class="absolute inset-x-0 bottom-0 opacity-40 group-hover/stats:opacity-70 pointer-events-none px-1 transition-opacity duration-500 h-12">
               <Sparkline :data="website.response_time_history" :color="getResponseTimeColorHex(website.responseTime)" />
            </div>

            <div class="flex flex-col gap-1 border-r border-neutral-100 dark:border-white/5 relative z-10">
              <span class="text-[10px] uppercase text-neutral-400 font-bold tracking-widest flex items-center gap-1">
                <UIcon name="i-heroicons-bolt" class="w-3 h-3" />
                {{ t('dashboard.response_time') }}
              </span>
              <div v-if="website.responseTime != null" class="text-xl font-semibold tabular-nums flex items-end gap-1" :class="getResponseTimeColor(website.responseTime)">
                <AnimatedNumber :value="website.responseTime" :precision="0" :durationMs="600" />
                <span class="text-[10px] font-semibold opacity-50 mb-0.5">ms</span>
              </div>
            </div>
            <div class="flex flex-col gap-1 pl-4 relative z-10">
              <span class="text-[10px] uppercase text-neutral-400 font-bold tracking-widest flex items-center gap-1">
                <UIcon name="i-heroicons-chart-bar-square" class="w-3 h-3" />
                {{ t('dashboard.uptime_30d') }}
              </span>
              <div class="text-xl font-semibold text-neutral-900 dark:text-white tabular-nums flex items-end gap-0.5">
                <AnimatedNumber :value="website.uptime" :precision="null" :durationMs="600" />
                <span class="text-[10px] font-semibold opacity-50 mb-0.5">%</span>
              </div>
            </div>
          </div>

          <div class="flex justify-between items-center transition-all duration-300">
            <div class="text-neutral-400 text-[10px] font-bold">
              {{ $t('dashboard.checked') }}: {{ formatCheckTime(website.lastCheck) }}
            </div>
            <div class="flex gap-1">
              <UButton 
                icon="i-heroicons-chart-bar" 
                variant="ghost" 
                color="primary" 
                class="hover:bg-primary-500/10 cursor-pointer" 
                square 
                :to="localePath(`/sites/${website.id}/history`)"
              />
              <UButton 
                icon="i-heroicons-pencil" 
                variant="ghost" 
                color="neutral" 
                class="hover:bg-neutral-100 dark:hover:bg-white/5 cursor-pointer" 
                square 
                @click="openEditModal(website)"
              />
              <UButton 
                icon="i-heroicons-trash" 
                variant="ghost" 
                color="error" 
                class="hover:bg-red-500/10 cursor-pointer" 
                square 
                @click="confirmDelete(website)"
              />
            </div>
          </div>
        </div>
      </div>

      <!-- Pagination -->
      <div
        v-if="sitesStore.paginationMeta && sitesStore.paginationMeta.lastPage > 1"
        class="flex items-center justify-between mt-8"
      >
        <p class="text-sm text-neutral-500">
          {{ t('sites.pagination.showing', { from: sitesStore.paginationMeta.from, to: sitesStore.paginationMeta.to, total: sitesStore.paginationMeta.total }) }}
        </p>
        <div class="[&_button]:cursor-pointer">
          <UPagination
            :page="currentPage"
            :total="sitesStore.paginationMeta.total"
            :items-per-page="PER_PAGE"
            :disabled="isLoading"
            @update:page="goToPage"
          />
        </div>
      </div>

      <!-- Delete Confirmation Modal -->
      <UModal v-model:open="isDeleteModalOpen" :title="t('sites.confirm_delete')" :description="t('sites.delete_question')">
        <template #body>
          <div class="p-2">
            <p class="text-sm text-neutral-500">
              {{ $t('sites.confirm_delete_name') }}: <strong class="text-neutral-900 dark:text-white">{{ siteToDelete?.name }}</strong>
            </p>
          </div>
        </template>

        <template #footer>
          <div class="flex justify-end gap-3 w-full">
            <UButton color="neutral" variant="ghost" @click="isDeleteModalOpen = false">
              {{ t('common.cancel') }}
            </UButton>
            <UButton color="error" :loading="isDeleting" @click="handleDelete">
              {{ $t('sites.table.delete') }}
            </UButton>
          </div>
        </template>
      </UModal>

    <!-- Site Form Modal -->
    <SiteFormModal v-model:open="isSiteModalOpen" :site-id="editingSiteId" :site-data="selectedSite" @success="handleSiteSuccess" />

    <!-- Limit Reached Modal -->
    <SiteLimitModal v-model:open="isLimitModalOpen" />

    </main>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch, onUnmounted, onMounted } from 'vue';
import { useI18n, useLocalePath } from '#i18n';
import { useAuth, useRuntimeConfig } from '#imports';
import { useSitesStore } from '~/stores/sites';
import { formatDistanceToNow } from 'date-fns';
import { uk, pl, enUS } from 'date-fns/locale';

const { t, locale } = useI18n();
const toast = useToast();
const localePath = useLocalePath();
const config = useRuntimeConfig();
const { token, user, fetchUser } = useAuth();
const { $echo } = useNuxtApp() as any;
const sitesStore = useSitesStore();
const { canAddSite } = usePlan();
const realtimeDebugEnabled = import.meta.client && localStorage.getItem('debug:realtime') === '1';
const nowTick = ref(Date.now());
let relativeTimeTimer: ReturnType<typeof setInterval> | null = null;

const websites = computed(() => sitesStore.sites);
const isLoading = computed(() => sitesStore.loading);
const fetchError = computed(() => sitesStore.error);

const currentPage = ref(1);
const PER_PAGE = 9;

const searchQuery = ref('');
const filterStatus = ref('');
const isDeleteModalOpen = ref(false);
const isLimitModalOpen = ref(false);
const isDeleting = ref(false);
const siteToDelete = ref<any>(null);

const isSiteModalOpen = ref(false);
const editingSiteId = ref<number | null>(null);
const selectedSite = ref<any>(null);

// --- Bulk selection (change check interval for many sites at once) ---
const selectedSiteIds = ref<number[]>([]);

function isSiteSelected(id: number) {
  return selectedSiteIds.value.includes(id);
}

function toggleSiteSelection(id: number) {
  selectedSiteIds.value = isSiteSelected(id)
    ? selectedSiteIds.value.filter(selectedId => selectedId !== id)
    : [...selectedSiteIds.value, id];
}

// --- Computed ---
const summaryStats = computed(() => [
  { label: t('dashboard.total_nodes'), value: sitesStore.statusCounts.total, icon: 'i-heroicons-server-stack' },
  { label: t('dashboard.online_nodes'), value: sitesStore.statusCounts.online, icon: 'i-heroicons-check-circle' },
  { label: t('dashboard.slow_nodes'), value: sitesStore.statusCounts.slow, icon: 'i-heroicons-clock' },
  { label: t('dashboard.offline_nodes'), value: sitesStore.statusCounts.offline, icon: 'i-heroicons-exclamation-triangle' },
]);

const filteredWebsites = computed(() => {
  if (!websites.value) return [];
  
  return websites.value.filter(site => {
    const name = (site.name || '').toLowerCase();
    const url = (site.url || '').toLowerCase();
    const query = (searchQuery.value || '').toLowerCase();

    return name.includes(query) || url.includes(query);
  });
});

const showSitesLoader = computed(() => isLoading.value);

watch(filteredWebsites, (visible) => {
  const visibleIds = new Set(visible.map(site => site.id));
  const kept = selectedSiteIds.value.filter(id => visibleIds.has(id));
  if (kept.length !== selectedSiteIds.value.length) {
    selectedSiteIds.value = kept;
  }
});

// --- Async Logic ---
async function loadSites() {
  await sitesStore.fetchSites(true, undefined, currentPage.value, PER_PAGE, filterStatus.value || undefined);
}

async function handleStatusChange() {
  currentPage.value = 1;
  await loadSites();
}

async function handleSiteSuccess(siteId?: number) {
  if (siteId && editingSiteId.value) {
    // Editing an existing site — in-place update is sufficient
    await sitesStore.fetchSiteById(siteId);
  } else {
    // New site created — reload page so it appears in the list
    await loadSites();
  }
}

async function goToPage(page: number) {
  currentPage.value = page;
  await sitesStore.fetchSites(false, undefined, page, PER_PAGE, filterStatus.value || undefined);
}

// Watch token to load data when it becomes available
watch(token, (newToken) => {
  if (newToken && websites.value.length === 0) {
    sitesStore.fetchSites(false, undefined, currentPage.value, PER_PAGE, filterStatus.value || undefined);
  }
}, { immediate: true });

watch(() => user.value?.id, (newUserId, oldUserId) => {
  if (!$echo) {
    if (realtimeDebugEnabled) {
      console.warn('[realtime][dashboard] Echo instance is unavailable');
    }
    return;
  }

  if (oldUserId) {
    if (realtimeDebugEnabled) {
      console.info('[realtime][dashboard] Unsubscribing from user channel', { userId: oldUserId });
    }
    $echo.private(`App.Models.User.${oldUserId}`).stopListening('.site.status.updated');
  }

  if (!newUserId) {
    if (realtimeDebugEnabled) {
      console.warn('[realtime][dashboard] userId is empty, subscription skipped');
    }
    return;
  }

  if (realtimeDebugEnabled) {
    console.info('[realtime][dashboard] Subscribing to user channel', { userId: newUserId });
  }

  $echo.private(`App.Models.User.${newUserId}`)
    .listen('.site.status.updated', (payload: any) => {
      if (realtimeDebugEnabled) {
        console.info('[realtime][dashboard] Received .site.status.updated event', payload);
      }
      const siteId = Number(payload?.site_id);
      if (!Number.isFinite(siteId) || siteId <= 0) {
        return;
      }
      sitesStore.syncSitesFromRealtimeSignal(siteId);
    });
}, { immediate: true });

onUnmounted(() => {
  if (user.value?.id && $echo) {
    if (realtimeDebugEnabled) {
      console.info('[realtime][dashboard] Cleanup subscription', { userId: user.value.id });
    }
    $echo.private(`App.Models.User.${user.value.id}`).stopListening('.site.status.updated');
  }

  if (relativeTimeTimer) {
    clearInterval(relativeTimeTimer);
    relativeTimeTimer = null;
  }
});

onMounted(() => {
  relativeTimeTimer = setInterval(() => {
    nowTick.value = Date.now();
  }, 60_000);
  fetchUser();
});
// Refresh after action
function handleRefresh() {
  loadSites();
}

function openAddModal() {
  if (user.value && !user.value.is_verified) {
    toast.add({ title: t('auth.verify_email.verify_email_blocked'), color: 'warning' });
    return;
  }
  if (!canAddSite.value) {
    isLimitModalOpen.value = true;
    return;
  }
  editingSiteId.value = null;
  selectedSite.value = null;
  isSiteModalOpen.value = true;
}

function openEditModal(site: any) {
  editingSiteId.value = site.id;
  selectedSite.value = site;
  isSiteModalOpen.value = true;
}

function confirmDelete(site: any) {
  siteToDelete.value = site;
  isDeleteModalOpen.value = true;
}

async function handleDelete() {
  if (!siteToDelete.value) return;
  
  isDeleting.value = true;
  try {
    await $fetch(`${config.public.apiBase}/api/v1/sites/${siteToDelete.value.id}`, {
      method: 'DELETE',
      headers: {
        'Accept': 'application/json',
        'X-Frontend-Key': config.public.frontendKey as string,
        'Authorization': `Bearer ${token.value}`
      }
    });
    
    await sitesStore.fetchSites(true, undefined, currentPage.value, PER_PAGE, filterStatus.value || undefined);
    isDeleteModalOpen.value = false;
  } catch (error) {
    console.error('Failed to delete site:', error);
    toast.add({ title: t('sites.delete_error'), color: 'error' });
  } finally {
    isDeleting.value = false;
    siteToDelete.value = null;
  }
}

function getStatusClasses(status: string) {
  switch (status) {
    case 'Online': return 'bg-green-500/5 text-green-600 dark:text-green-400 border-green-500/10';
    case 'Offline': return 'bg-red-500/5 text-red-600 dark:text-red-500 border-red-500/10';
    case 'Warning': return 'bg-yellow-500/5 text-yellow-600 dark:text-yellow-500 border-yellow-500/10';
    case 'Pending': return 'bg-neutral-500/5 text-neutral-500 dark:text-neutral-400 border-neutral-500/10';
    default: return 'bg-neutral-500/5 text-neutral-500 border-neutral-500/10';
  }
}

function getResponseTimeColor(time: number) {
  if (time === 0) return 'text-neutral-400';
  if (time > 500) return 'text-red-500';
  if (time > 200) return 'text-yellow-500';
  return 'text-green-600 dark:text-green-400';
}

function getResponseTimeColorHex(time: number) {
  if (time === 0) return '#a3a3a3'; // neutral-400
  if (time > 500) return '#ef4444'; // red-500
  if (time > 200) return '#eab308'; // yellow-500
  return '#16a34a'; // green-600 — matches getResponseTimeColor
}

function getBadgeIcon(slug: string) {
  if (!slug) return 'i-heroicons-question-mark-circle';
  const s = slug.toLowerCase();
  if (s.includes('ping')) return 'i-heroicons-signal';
  if (s.includes('http')) return 'i-heroicons-globe-alt';
  if (s.includes('ssl')) return 'i-heroicons-shield-check';
  if (s.includes('dns')) return 'i-heroicons-server';
  if (s.includes('port')) return 'i-heroicons-bolt';
  return 'i-heroicons-adjustments-horizontal';
}

function getBadgeClass(slug: string) {
  if (!slug) return 'bg-neutral-50 text-neutral-600 border-neutral-200';
  const s = slug.toLowerCase();
  if (s.includes('ping')) return 'bg-emerald-500/10! text-emerald-500! border-emerald-500/20!';
  if (s.includes('http')) return 'bg-blue-500/10! text-blue-500! border-blue-500/20!';
  if (s.includes('ssl')) return 'bg-amber-500/10! text-amber-500! border-amber-500/20!';
  if (s.includes('dns')) return 'bg-pink-500/10! text-pink-500! border-pink-500/20!';
  if (s.includes('port')) return 'bg-violet-500/10! text-violet-500! border-violet-500/20!';
  return 'bg-neutral-500/10! text-neutral-500! border-neutral-500/20!';
}

const locales = { uk, pl, en: enUS };

function formatCheckTime(dateStr: string) {
  // Reactive dependency for periodic re-render of relative timestamps.
  nowTick.value;

  if (!dateStr || dateStr === 'Never') return t('dashboard.never');
  
  try {
    const date = new Date(dateStr);
    return formatDistanceToNow(date, { 
      addSuffix: true, 
      locale: locales[locale.value as keyof typeof locales] || enUS 
    });
  } catch (e) {
    return dateStr;
  }
}

async function copyToClipboard(text: string) {
  if (!text) return;
  
  try {
    await navigator.clipboard.writeText(text);
    toast.add({
      title: t('dashboard.copied'),
      color: 'success',
      icon: 'i-heroicons-check-circle',
      description: text
    });
  } catch (err) {
    console.error('Failed to copy text: ', err);
  }
}

definePageMeta({
  middleware: 'auth'
});
</script>