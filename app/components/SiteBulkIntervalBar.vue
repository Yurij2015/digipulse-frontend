<template>
  <div class="flex flex-col md:flex-row md:items-center gap-4 p-4 rounded-2xl border border-primary-500/40 bg-primary-500/5">
    <span class="text-sm font-bold text-primary-600 dark:text-primary-400">
      {{ t('bulk_interval.selected', { count }) }}
    </span>

    <div class="flex flex-col sm:flex-row sm:items-center gap-3 md:ml-auto">
      <USelect
        v-model="interval"
        :items="intervalOptions"
        :placeholder="t('bulk_interval.interval_placeholder')"
        :disabled="saving"
        class="w-full sm:w-48"
      />
      <UButton
        icon="i-heroicons-clock"
        color="primary"
        :loading="saving"
        :disabled="!interval || count === 0"
        class="font-bold cursor-pointer"
        @click="requestApply"
      >
        {{ t('bulk_interval.apply') }}
      </UButton>
      <UButton variant="ghost" color="neutral" :disabled="saving" class="cursor-pointer" @click="emit('clear')">
        {{ t('bulk_interval.clear') }}
      </UButton>
    </div>

    <UModal
      v-model:open="isConfirmOpen"
      :title="t('bulk_interval.confirm_title', { count })"
      :description="t('bulk_interval.confirm_desc', { count, interval: selectedLabel })"
    >
      <template #footer>
        <div class="flex justify-end gap-3 w-full">
          <UButton color="neutral" variant="ghost" class="cursor-pointer" @click="isConfirmOpen = false">
            {{ t('common.cancel') }}
          </UButton>
          <UButton color="primary" :loading="saving" class="cursor-pointer" @click="apply">
            {{ t('bulk_interval.apply') }}
          </UButton>
        </div>
      </template>
    </UModal>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';
import { useI18n } from '#i18n';
import { useAuth, useRuntimeConfig } from '#imports';

/**
 * What to update, sent as-is to PATCH /api/v1/sites/bulk-interval:
 * either { site_ids: [...] } or { all: true, project_id?, status?, search?, exclude_ids? }.
 */
type BulkIntervalSelection =
  | { site_ids: number[] }
  | { all: true; project_id?: number | null; status?: string | null; search?: string | null; exclude_ids?: number[] };

const props = defineProps<{
  /** How many sites the action will touch (shown to the user). */
  count: number;
  selection: BulkIntervalSelection;
}>();

const emit = defineEmits<{ applied: [count: number]; clear: [] }>();

/** Ask for confirmation above this many sites. */
const CONFIRM_THRESHOLD = 10;

const { t } = useI18n();
const toast = useToast();
const config = useRuntimeConfig();
const { token } = useAuth();

const interval = ref<number | undefined>(undefined);
const saving = ref(false);
const isConfirmOpen = ref(false);

const intervalOptions = computed(() => [
  { label: t('add_website.freq_60s'), value: 60 },
  { label: t('add_website.freq_5m'), value: 300 },
  { label: t('add_website.freq_10m'), value: 600 },
  { label: t('add_website.freq_15m'), value: 900 },
  { label: t('add_website.freq_30m'), value: 1800 },
  { label: t('add_website.freq_1h'), value: 3600 },
  { label: t('add_website.freq_3h'), value: 10800 },
  { label: t('add_website.freq_6h'), value: 21600 },
  { label: t('add_website.freq_12h'), value: 43200 },
  { label: t('add_website.freq_24h'), value: 86400 },
]);

const selectedLabel = computed(() => intervalOptions.value.find(o => o.value === interval.value)?.label ?? '');

function requestApply() {
  if (!interval.value || props.count === 0) return;
  if (props.count > CONFIRM_THRESHOLD) {
    isConfirmOpen.value = true;
    return;
  }
  apply();
}

async function apply() {
  if (!interval.value) return;

  saving.value = true;
  try {
    const response = await $fetch<{ updated: number }>(`${config.public.apiBase}/api/v1/sites/bulk-interval`, {
      method: 'PATCH',
      headers: {
        'Accept': 'application/json',
        'X-Frontend-Key': config.public.frontendKey as string,
        'Authorization': `Bearer ${token.value}`,
      },
      body: { ...props.selection, update_interval: interval.value },
    });

    toast.add({ title: t('bulk_interval.success', { count: response.updated, interval: selectedLabel.value }), color: 'success' });
    isConfirmOpen.value = false;
    interval.value = undefined;
    emit('applied', response.updated);
  } catch (error) {
    console.error('Bulk interval update failed:', error);
    toast.add({ title: t('bulk_interval.error'), color: 'error' });
  } finally {
    saving.value = false;
  }
}
</script>
