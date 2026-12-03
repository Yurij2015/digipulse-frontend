<template>
  <div class="flex flex-col lg:flex-row min-h-screen bg-white dark:bg-neutral-950 text-neutral-900 dark:text-white transition-colors duration-500 mesh-bg">
    <AppSidebar />
    <BaseLoader :show="isDeleting" />

    <!-- Main Content -->
    <main class="flex-1 p-6 lg:p-12 overflow-y-auto lg:ml-72 h-screen">
      <header class="flex flex-col md:flex-row md:items-center justify-between gap-8 mb-16">
        <div>
          <h1 class="text-4xl font-black text-neutral-900 dark:text-white mb-3">{{ t('sites.title') }}</h1>
          <p class="text-neutral-500 font-medium">{{ t('sites.subtitle') }}</p>
          <div v-if="projectFilter" class="mt-3 flex items-center gap-2">
            <UBadge variant="subtle" color="primary" class="font-bold text-xs px-3 py-1 rounded-lg">
              <UIcon name="i-heroicons-folder" class="mr-1" />
              {{ activeProjectName || `Project #${projectFilter}` }}
            </UBadge>
            <UButton size="xs" variant="ghost" color="neutral" icon="i-heroicons-x-mark" :to="localePath('/sites')" class="cursor-pointer" />
          </div>
        </div>
        <UButton size="xl" icon="i-heroicons-plus-circle" class="bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 font-bold px-8 rounded-xl hover:scale-105 transition-transform cursor-pointer" @click="openAddModal">
          {{ t('sites.add_node') }}
        </UButton>
      </header>

      <!-- Management Table -->
      <div class="glass-card rounded-2xl border-neutral-200/50 dark:border-white/5 overflow-hidden">
        <div class="p-6 border-b border-neutral-100 dark:border-white/5 flex flex-col md:flex-row md:items-center justify-between gap-4">
          <UInput 
            v-model="search" 
            icon="i-heroicons-magnifying-glass" 
            :placeholder="t('dashboard.filter_placeholder')" 
            class="w-full md:w-96"
            size="md"
            :ui="{ base: 'bg-neutral-50 dark:bg-white/2 border-0 ring-1 ring-neutral-200 dark:ring-white/10 focus:ring-primary-500' }"
          />
        </div>

        <div v-if="!showSitesLoader && selectionCount > 0" class="px-6 pt-6 flex flex-col gap-3">
          <!-- "Select all N" banner (Gmail / GitHub pattern) -->
          <!-- Shown only when it adds something; the bar below already shows the count. -->
          <div
            v-if="selectAllMatching || totalMatching > selectionCount"
            class="flex flex-wrap items-center justify-center gap-2 px-4 py-2 rounded-xl bg-neutral-100 dark:bg-white/5 text-sm"
          >
            <template v-if="selectAllMatching">
              <span class="font-medium">{{ t('bulk_interval.all_matching_selected', { count: selectionCount }) }}</span>
              <UButton variant="link" color="primary" class="cursor-pointer p-0 font-bold" @click="clearSelection">
                {{ t('bulk_interval.clear') }}
              </UButton>
            </template>
            <template v-else-if="pageFullySelected && totalMatching > filteredRows.length">
              <span>{{ t('bulk_interval.page_selected', { count: filteredRows.length }) }}</span>
              <UButton variant="link" color="primary" class="cursor-pointer p-0 font-bold" @click="selectAllMatchingSites">
                {{ t('bulk_interval.select_all_matching', { count: totalMatching }) }}
              </UButton>
            </template>
            <template v-else>
              <UButton
                variant="link"
                color="primary"
                class="cursor-pointer p-0 font-bold"
                @click="selectAllMatchingSites"
              >
                {{ t('bulk_interval.select_all_matching', { count: totalMatching }) }}
              </UButton>
            </template>
          </div>

          <SiteBulkIntervalBar
            :count="selectionCount"
            :selection="bulkSelection"
            @applied="onBulkApplied"
            @clear="clearSelection"
          />
        </div>

        <TableSkeleton v-if="showSitesLoader" :rows="4" :columns="5" :actions="3" />

        <UTable v-else-if="filteredRows.length > 0" :data="filteredRows" :columns="columns" class="w-full">
          <!-- Select Column -->
          <template #select-header>
            <UCheckbox
              :model-value="headerCheckboxState"
              :aria-label="t('bulk_interval.select_all', { count: filteredRows.length })"
              class="cursor-pointer"
              @update:model-value="togglePage"
            />
          </template>
          <template #select-cell="{ row }">
            <UCheckbox
              :model-value="isSiteSelected(row.original.id)"
              :aria-label="row.original.name"
              class="cursor-pointer"
              @update:model-value="toggleSiteSelection(row.original.id)"
            />
          </template>

          <!-- Name Column -->
          <template #name-cell="{ row }">
            <div class="flex items-center gap-3">
              <div class="w-8 h-8 rounded-lg bg-primary-500/10 flex items-center justify-center text-primary-500">
                <UIcon name="i-heroicons-globe-alt" />
              </div>
              <span class="font-bold text-neutral-900 dark:text-white">{{ row.original.name }}</span>
            </div>
          </template>

          <!-- URL Column -->
          <template #url-cell="{ row }">
            <a :href="row.original.url" target="_blank" class="text-neutral-500 dark:text-neutral-400 hover:text-primary-500 transition-colors flex items-center gap-1 text-sm font-medium cursor-pointer">
              {{ row.original.url }} <UIcon name="i-heroicons-arrow-top-right-on-square" class="text-xs" />
            </a>
          </template>

          <!-- Server & Security Column -->
          <template #server-cell="{ row }">
            <div class="flex flex-col gap-1 py-1">
              <!-- Server Info -->
              <div v-if="row.original.server_info" class="flex items-center gap-1.5 text-[10px] font-medium text-neutral-500 dark:text-neutral-400">
                <UIcon name="i-heroicons-server" class="text-[10px]" />
                <span class="font-mono">{{ row.original.server_info.ip }}</span>
                <span v-if="row.original.server_info.country_code" class="flex items-center gap-1">
                  <span class="text-neutral-300 dark:text-white/10">•</span>
                  <span>{{ row.original.server_info.country_code }}</span>
                </span>
                <span v-if="row.original.server_info.isp" class="flex items-center gap-1">
                  <span class="text-neutral-300 dark:text-white/10">•</span>
                  <span class="truncate max-w-20">{{ row.original.server_info.isp }}</span>
                </span>
              </div>
              
              <!-- SSL Info -->
              <div v-if="row.original.ssl_info" class="flex items-center gap-1.5 text-[10px] font-bold">
                <UIcon 
                  :name="row.original.ssl_info.days_remaining < 7 ? 'i-heroicons-exclamation-triangle' : 'i-heroicons-shield-check'" 
                  :class="row.original.ssl_info.days_remaining < 7 ? 'text-error-500' : 'text-emerald-500'" 
                />
                <span :class="row.original.ssl_info.days_remaining < 7 ? 'text-error-500' : 'text-emerald-500'">
                  SSL: {{ row.original.ssl_info.days_remaining }} days
                </span>
              </div>

              <!-- Ping Info -->
              <div v-if="row.original.ping_info" class="flex items-center gap-1.5 text-[10px] font-medium text-neutral-500 dark:text-neutral-400">
                <UIcon name="i-heroicons-signal" class="text-[10px]" />
                <span>{{ t('dashboard.ping') }}: <span class="font-bold text-neutral-700 dark:text-neutral-300">{{ row.original.ping_info.latency }}ms</span></span>
              </div>

              <div v-if="!row.original.server_info && !row.original.ssl_info && !row.original.ping_info" class="text-[10px] text-neutral-400 font-medium italic">
                {{ t('sites.pending_check') }}
              </div>
            </div>
          </template>

          <!-- Status Column -->
          <template #status-cell="{ row }">
            <div :class="[
              'inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-[10px] font-black uppercase border',
              getStatusClasses(row.original.status || 'Offline')
            ]">
              <div class="w-1 h-1 rounded-full bg-current" :class="{ 'pulse-neon': row.original.status === 'Online' }"></div>
              {{ row.original.status || 'Offline' }}
            </div>
          </template>

          <!-- Monitoring Column -->
          <template #monitoring-cell="{ row }">
            <div class="flex flex-col gap-1.5 items-start py-1">
              <template v-if="(row.original.configurations?.length || row.original.checks?.length)">
                <UBadge 
                  v-for="config in (row.original.configurations || row.original.checks)" 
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
              </template>
              <div v-else class="flex items-center gap-1.5 px-2 py-0.5 rounded-md bg-amber-500/5 border border-amber-500/10">
                <UIcon name="i-heroicons-exclamation-triangle" class="text-amber-500 text-[10px]" />
                <span class="text-[9px] font-bold text-amber-600/80 uppercase tracking-tight">
                  {{ t('sites.table_no_monitoring') }}
                </span>
              </div>
            </div>
          </template>

          <!-- Actions Column -->
          <template #actions-cell="{ row }">
            <div class="flex items-center gap-2">
              <UButton icon="i-heroicons-chart-bar" variant="ghost" color="primary" size="sm" :to="localePath(`/sites/${row.original.id}/history`)" class="cursor-pointer" />
              <UButton icon="i-heroicons-pencil" variant="ghost" color="neutral" size="sm" @click="openEditModal(row.original)" class="cursor-pointer" />
              <UButton icon="i-heroicons-trash" variant="ghost" color="error" size="sm" @click="confirmDelete(row.original)" class="cursor-pointer" />
            </div>
          </template>
          <template #actions-data="{ row }">
            <div class="flex items-center gap-2">
              <UButton icon="i-heroicons-chart-bar" variant="ghost" color="primary" size="sm" :to="localePath(`/sites/${row.original.id}/history`)" class="cursor-pointer" />
              <UButton icon="i-heroicons-pencil" variant="ghost" color="neutral" size="sm" @click="openEditModal(row.original)" class="cursor-pointer" />
              <UButton icon="i-heroicons-trash" variant="ghost" color="error" size="sm" @click="confirmDelete(row.original)" class="cursor-pointer" />
            </div>
          </template>
        </UTable>

        <!-- Pagination -->
        <div
          v-if="!showSitesLoader && sitesStore.paginationMeta && sitesStore.paginationMeta.lastPage > 1"
          class="flex items-center justify-between px-6 py-4 border-t border-neutral-100 dark:border-white/5"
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

        <!-- Empty State -->
        <div v-else-if="filteredRows.length === 0" class="flex flex-col items-center justify-center py-24 px-6">
          <div class="w-20 h-20 rounded-3xl bg-neutral-50 dark:bg-white/5 flex items-center justify-center text-neutral-300 dark:text-neutral-700 mb-6">
            <UIcon name="i-heroicons-circle-stack" class="text-4xl" />
          </div>
          <h3 class="text-xl font-black text-neutral-900 dark:text-white mb-2">{{ t('sites.empty_title') }}</h3>
          <p class="text-neutral-500 max-w-xs text-center mb-6">{{ t('sites.empty_desc') }}</p>
          <UButton icon="i-heroicons-plus-circle" class="bg-neutral-900 dark:bg-white text-white dark:text-neutral-900 font-bold px-6 rounded-xl hover:scale-105 transition-transform cursor-pointer" @click="openAddModal">
            {{ t('sites.add_node') }}
          </UButton>
        </div>
      </div>
    </main>

    <!-- Delete Confirmation Modal -->
    <UModal v-model:open="isDeleteModalOpen" :title="t('sites.confirm_delete')" :description="t('sites.delete_question')">
      <template #body>
        <div class="p-2">
          <p class="text-sm text-neutral-500">
            {{ t('sites.confirm_delete_name') }}: <strong class="text-neutral-900 dark:text-white">{{ siteToDelete?.name }}</strong>
          </p>
        </div>
      </template>

      <template #footer>
        <div class="flex justify-end gap-3 w-full">
          <UButton color="neutral" variant="ghost" @click="isDeleteModalOpen = false" class="cursor-pointer">
            {{ t('common.cancel') }}
          </UButton>
          <UButton color="error" :loading="isDeleting" @click="handleDelete" class="cursor-pointer">
            {{ t('sites.table.delete') }}
          </UButton>
        </div>
      </template>
    </UModal>

    <!-- Site Form Modal -->
    <SiteFormModal v-model:open="isSiteModalOpen" :site-id="editingSiteId" :site-data="selectedSite" @success="handleSiteSuccess" />

    <!-- Limit Reached Modal -->
    <SiteLimitModal v-model:open="isLimitModalOpen" />

  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch, onUnmounted } from 'vue';
import { useI18n, useLocalePath } from '#i18n';
import { useAuth, useRuntimeConfig, useToast, useRoute } from '#imports';
import { useSitesStore } from '~/stores/sites';
import { useProjectsStore } from '~/stores/projects';

const { t } = useI18n();
const localePath = useLocalePath();
const config = useRuntimeConfig();
const route = useRoute();
const { token, user } = useAuth();
const toast = useToast();
const { $echo } = useNuxtApp() as any;
const sitesStore = useSitesStore();
const projectsStore = useProjectsStore();
const { canAddSite } = usePlan();
const realtimeDebugEnabled = import.meta.client && localStorage.getItem('debug:realtime') === '1';

// --- State ---
const search = ref('');
const debouncedSearch = ref('');
let searchTimer: ReturnType<typeof setTimeout> | null = null;
const currentPage = ref(1);
const PER_PAGE = 10;
const sites = computed(() => sitesStore.sites || []);
const isLoading = computed(() => sitesStore.loading);
const isDeleteModalOpen = ref(false);
const isLimitModalOpen = ref(false);
const isDeleting = ref(false);
const siteToDelete = ref<any>(null);
const isSiteModalOpen = ref(false);
const editingSiteId = ref<number | null>(null);
const selectedSite = ref<any>(null);

// Project filter from query param
const projectFilter = computed(() => {
  const val = route.query.project;
  return val ? Number(val) : null;
});

const activeProjectName = computed(() => {
  if (!projectFilter.value) return null;
  const project = projectsStore.projects.find(p => p.id === projectFilter.value);
  return project?.name || null;
});

const columns = computed(() => [
  { id: 'select' },
  { accessorKey: 'name', header: t('sites.table.name') },
  { accessorKey: 'url', header: t('sites.table.url') },
  { accessorKey: 'server', header: t('sites.table.infrastructure') },
  { accessorKey: 'status', header: t('sites.table.status') },
  { accessorKey: 'monitoring', header: t('sites.table.monitors') },
  { id: 'actions', header: t('sites.table.actions') }
]);

const filteredRows = computed(() => {
  let result = sites.value;

  // Client-side project filter — ensures correct results even if the store
  // contains stale all-sites data from a prior fetch (e.g., from dashboard).
  if (projectFilter.value) {
    result = result.filter((site) => {
      const siteProjectId = site.project_id ?? site.project?.id;
      return Number(siteProjectId) === projectFilter.value;
    });
  }

  return result;
});

const showSitesLoader = computed(() => isLoading.value || sitesStore.lastFetched === null);

// --- Bulk selection (change check interval for many sites at once) ---
// Two modes, like Gmail / GitHub: explicit ids from the current page, or
// "all sites matching the current filters" (server-side, minus exclusions).
const selectedSiteIds = ref<number[]>([]);
const selectAllMatching = ref(false);
const excludedSiteIds = ref<number[]>([]);

const totalMatching = computed(() => sitesStore.paginationMeta?.total ?? filteredRows.value.length);

function isSiteSelected(id: number) {
  return selectAllMatching.value
    ? !excludedSiteIds.value.includes(id)
    : selectedSiteIds.value.includes(id);
}

function toggleIn(list: number[], id: number) {
  return list.includes(id) ? list.filter(x => x !== id) : [...list, id];
}

function toggleSiteSelection(id: number) {
  if (selectAllMatching.value) {
    excludedSiteIds.value = toggleIn(excludedSiteIds.value, id);
  } else {
    selectedSiteIds.value = toggleIn(selectedSiteIds.value, id);
  }
}

const pageFullySelected = computed(() =>
  filteredRows.value.length > 0 && filteredRows.value.every(site => isSiteSelected(site.id)),
);

const headerCheckboxState = computed<boolean | 'indeterminate'>(() => {
  if (pageFullySelected.value) return true;
  return filteredRows.value.some(site => isSiteSelected(site.id)) ? 'indeterminate' : false;
});

function togglePage(value: boolean | 'indeterminate') {
  const pageIds = filteredRows.value.map(site => site.id);
  if (selectAllMatching.value) {
    excludedSiteIds.value = value === true
      ? excludedSiteIds.value.filter(id => !pageIds.includes(id))
      : [...new Set([...excludedSiteIds.value, ...pageIds])];
    return;
  }
  selectedSiteIds.value = value === true
    ? [...new Set([...selectedSiteIds.value, ...pageIds])]
    : selectedSiteIds.value.filter(id => !pageIds.includes(id));
}

function selectAllMatchingSites() {
  selectAllMatching.value = true;
  excludedSiteIds.value = [];
  selectedSiteIds.value = [];
}

function clearSelection() {
  selectAllMatching.value = false;
  excludedSiteIds.value = [];
  selectedSiteIds.value = [];
}

const selectionCount = computed(() =>
  selectAllMatching.value
    ? Math.max(totalMatching.value - excludedSiteIds.value.length, 0)
    : selectedSiteIds.value.length,
);

const bulkSelection = computed(() =>
  selectAllMatching.value
    ? {
        all: true as const,
        project_id: projectFilter.value,
        search: debouncedSearch.value || null,
        exclude_ids: excludedSiteIds.value,
      }
    : { site_ids: selectedSiteIds.value },
);

async function onBulkApplied() {
  clearSelection();
  await refreshSites();
}

// Fetch projects when token becomes available
watch(token, (newToken) => {
    if (newToken) {
        projectsStore.fetchProjects();
    }
}, { immediate: true });

// Search runs on the server across all pages (debounced)
watch(search, (value) => {
  if (searchTimer) clearTimeout(searchTimer);
  searchTimer = setTimeout(() => { debouncedSearch.value = value.trim(); }, 300);
});

// Fetch sites when token, project filter or search changes; a new filter resets the selection
watch([token, projectFilter, debouncedSearch], async ([newToken, newProjectId, newSearch]) => {
    clearSelection();
    if (newToken) {
        currentPage.value = 1;
        await sitesStore.fetchSites(true, newProjectId as number | null, 1, PER_PAGE, undefined, newSearch as string);
    }
}, { immediate: true });

watch(() => user.value?.id, (newUserId, oldUserId) => {
  if (!$echo) {
    if (realtimeDebugEnabled) {
      console.warn('[realtime][sites] Echo instance is unavailable');
    }
    return;
  }

  if (oldUserId) {
    if (realtimeDebugEnabled) {
      console.info('[realtime][sites] Unsubscribing from user channel', { userId: oldUserId });
    }
    $echo.private(`App.Models.User.${oldUserId}`).stopListening('.site.status.updated');
  }

  if (!newUserId) {
    if (realtimeDebugEnabled) {
      console.warn('[realtime][sites] userId is empty, subscription skipped');
    }
    return;
  }

  if (realtimeDebugEnabled) {
    console.info('[realtime][sites] Subscribing to user channel', { userId: newUserId });
  }

  $echo.private(`App.Models.User.${newUserId}`)
    .listen('.site.status.updated', (payload: any) => {
      if (realtimeDebugEnabled) {
        console.info('[realtime][sites] Received .site.status.updated event', payload);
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
      console.info('[realtime][sites] Cleanup subscription', { userId: user.value.id });
    }
    $echo.private(`App.Models.User.${user.value.id}`).stopListening('.site.status.updated');
  }
});

// Refresh function
const refreshSites = async () => {
    await sitesStore.fetchSites(true, projectFilter.value, currentPage.value, PER_PAGE, undefined, debouncedSearch.value);
};

const handleSiteSuccess = async (siteId?: number) => {
    if (siteId) {
        await sitesStore.fetchSiteById(siteId);
    } else {
        await refreshSites();
    }
};

async function goToPage(page: number) {
  currentPage.value = page;
  await sitesStore.fetchSites(true, projectFilter.value, page, PER_PAGE, undefined, debouncedSearch.value);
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
    
    await refreshSites();
    isDeleteModalOpen.value = false;
  } catch (error) {
    console.error('Failed to delete site:', error);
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

definePageMeta({
  middleware: 'auth'
});
</script>


