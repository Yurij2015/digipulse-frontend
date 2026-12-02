<template>
  <div
    class="flex flex-col md:flex-row md:items-center gap-4 p-4 mb-6 rounded-2xl border transition-colors"
    :class="selectedIds.length
      ? 'border-primary-500/40 bg-primary-500/5'
      : 'border-neutral-200 dark:border-white/10 bg-white dark:bg-white/2'"
  >
    <UCheckbox
      :model-value="allState"
      :label="t('bulk_interval.select_all', { count: sites.length })"
      :disabled="sites.length === 0 || saving"
      class="cursor-pointer"
      @update:model-value="toggleAll"
    />

    <span v-if="selectedIds.length" class="text-sm font-bold text-primary-600 dark:text-primary-400">
      {{ t('bulk_interval.selected', { count: selectedIds.length }) }}
    </span>

    <div class="flex flex-col sm:flex-row sm:items-center gap-3 md:ml-auto">
      <USelect
        v-model="interval"
        :items="intervalOptions"
        :placeholder="t('bulk_interval.interval_placeholder')"
        :disabled="!selectedIds.length || saving"
        class="w-full sm:w-48"
      />
      <UButton
        icon="i-heroicons-clock"
        color="primary"
        :loading="saving"
        :disabled="!selectedIds.length || !interval"
        class="font-bold cursor-pointer"
        @click="apply"
      >
        {{ t('bulk_interval.apply') }}
      </UButton>
      <UButton
        v-if="selectedIds.length"
        variant="ghost"
        color="neutral"
        :disabled="saving"
        class="cursor-pointer"
        @click="selectedIds = []"
      >
        {{ t('bulk_interval.clear') }}
      </UButton>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';
import { useI18n } from '#i18n';
import { useAuth, useRuntimeConfig } from '#imports';

const props = defineProps<{
  /** Sites currently visible on the page (the "select all" scope). */
  sites: Array<{ id: number }>;
}>();

const emit = defineEmits<{ applied: [count: number] }>();

const selectedIds = defineModel<number[]>({ default: () => [] });

const { t } = useI18n();
const toast = useToast();
const config = useRuntimeConfig();
const { token } = useAuth();

const interval = ref<number | undefined>(undefined);
const saving = ref(false);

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

const allState = computed<boolean | 'indeterminate'>(() => {
  if (!props.sites.length || !selectedIds.value.length) return false;
  const selected = new Set(selectedIds.value);
  const visibleSelected = props.sites.filter(s => selected.has(s.id)).length;
  if (visibleSelected === props.sites.length) return true;
  return visibleSelected > 0 ? 'indeterminate' : false;
});

function toggleAll(value: boolean | 'indeterminate') {
  selectedIds.value = value === true ? props.sites.map(s => s.id) : [];
}

async function apply() {
  if (!selectedIds.value.length || !interval.value) return;

  saving.value = true;
  try {
    const response = await $fetch<{ updated: number }>(`${config.public.apiBase}/api/v1/sites/bulk-interval`, {
      method: 'PATCH',
      headers: {
        'Accept': 'application/json',
        'X-Frontend-Key': config.public.frontendKey as string,
        'Authorization': `Bearer ${token.value}`,
      },
      body: {
        site_ids: selectedIds.value,
        update_interval: interval.value,
      },
    });

    const label = intervalOptions.value.find(o => o.value === interval.value)?.label ?? '';
    toast.add({ title: t('bulk_interval.success', { count: response.updated, interval: label }), color: 'success' });
    selectedIds.value = [];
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
