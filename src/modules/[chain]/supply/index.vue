<script lang="ts" setup>
import { computed, onBeforeUnmount, ref, watch } from 'vue';
import { useBlockchain } from '@/stores';
import { PageRequest, type Coin, type DenomMetadata, type PaginatedResponse } from '@/types';
import PaginationBar from '@/components/PaginationBar.vue';
import Loading from '@/components/Loading.vue';

const props = defineProps<{ chain: string; groupByMetadata?: boolean }>();
const chainStore = useBlockchain();
const grouped = ref(props.groupByMetadata ?? false);
const search = ref('');
const loading = ref(true);
const failed = ref(false);
const limit = new PageRequest().limit;
const total = ref('');
const visible = ref<Record<string, number>>({});
watch(search, () => { visible.value = {}; });
const list = ref<ReturnType<typeof supplyRows>>([]);
const groups = computed(() => {
  if (!grouped.value) return [{ title: '', rows: list.value, count: list.value.length }];
  const query = search.value.trim().toLowerCase();
  const matches = list.value.filter(item =>
    [item.denom, item.info, item.base].some(text => text.toLowerCase().includes(query))
  );
  return [
    { title: 'Recognized assets', rows: matches.filter(item => item.recognized) },
    { title: 'Other denominations (base units)', rows: matches.filter(item => !item.recognized) },
  ].filter(group => group.rows.length).map(({ title, rows }) => ({
    title, count: rows.length, rows: rows.slice(0, visible.value[title] || limit),
  }));
});

// Symbols and suffixes can refer to unrelated assets. Match a unique base only.
function byBase<T extends { base: string }>(items: T[]) {
  const index = new Map<string, T | undefined>();
  for (const item of items) index.set(item.base, index.has(item.base) ? undefined : item);
  return index;
}

function supplyRows(coins: Coin[], metadata: DenomMetadata[]) {
  const assets = byBase(chainStore.current?.assets || []);
  const bank = byBase(metadata);
  return coins.map(({ denom: base, amount }) => {
    if (!base || !/^\d+$/.test(amount)) throw new Error('Invalid supply entry');
    const asset = assets.get(base);
    const meta = bank.get(base);
    // Factory and IBC records may only repeat the base or a transfer path.
    const units = meta?.denom_units.filter(u => u.denom === meta.display);
    const named = meta?.display?.trim() && !meta.display.includes('/') &&
      (meta.display !== base || (meta.symbol && meta.symbol.toLowerCase() !== base.toLowerCase()));
    const display = asset?.denom_units.find(u => u.denom.toLowerCase() === asset.display.toLowerCase());
    const exponent = display?.exponent ?? (named && units?.length === 1 ? units[0].exponent : undefined);
    const recognized = exponent !== undefined && Number.isInteger(exponent) && exponent >= 0 && exponent <= 255;
    if (recognized && exponent) {
      const digits = amount.padStart(exponent + 1, '0');
      const fraction = digits.slice(-exponent).replace(/0+$/, '');
      amount = digits.slice(0, -exponent) + (fraction ? '.' + fraction : '');
    }
    return {
      base, amount, recognized,
      denom: asset?.symbol || (recognized && (meta?.symbol || meta?.display)) || base.split('/').pop()!,
      info: meta?.display || asset?.display || base,
      logo: asset?.logo_URIs?.svg || asset?.logo_URIs?.png,
    };
  });
}

let revision = 0;
onBeforeUnmount(() => { revision++; });
async function pageload(page: number) {
  const run = ++revision;
  const rpc = chainStore.rpc;
  loading.value = true;
  failed.value = false;
  visible.value = {};
  try {
    if (grouped.value) {
      const [coins, metadata] = await Promise.all([
        collect(p => rpc.getBankSupply(p), data => data.supply),
        collect(p => rpc.getBankDenomMetadata(p), data => data.metadatas),
      ]);
      if (run === revision) list.value = supplyRows(coins, metadata);
    } else {
      const request = new PageRequest();
      request.setPage(page);
      const [supply, metadata] = await Promise.all([rpc.getBankSupply(request), rpc.getBankDenomMetadata()]);
      if (run !== revision) return;
      total.value = supply.pagination.total || '0';
      list.value = supplyRows(supply.supply, metadata.metadatas);
    }
  } catch {
    if (run === revision) {
      failed.value = true;
      loading.value = false;
      revision++; // Stop the other cursor after either request fails.
    }
  } finally {
    if (run === revision) loading.value = false;
  }

  // Group across the whole supply only when requested. Each endpoint has its own cursor.
  async function collect<T extends PaginatedResponse, R>(read: (p: PageRequest) => Promise<T>, items: (data: T) => R[]) {
    const request = new PageRequest();
    request.limit = 200;
    request.count_total = false;
    const seen = new Set<string>();
    const result: R[] = [];
    while (run === revision) {
      const data = await read(request);
      result.push(...items(data));
      const key = data.pagination?.next_key;
      if (!key) break;
      if (typeof key !== 'string' || seen.has(key)) throw new Error('Invalid pagination key');
      seen.add(key);
      request.key = encodeURIComponent(key);
    }
    return result;
  }
}

watch([() => props.chain, grouped], () => {
  search.value = '';
  pageload(1);
}, { immediate: true });
</script>
<template>
  <div class="overflow-auto bg-base-100">
    <div class="flex flex-wrap items-center gap-3 p-3">
      <label class="flex items-center gap-2 cursor-pointer">
        <input v-model="grouped" type="checkbox" class="checkbox checkbox-sm" />
        Group by token metadata
      </label>
      <input v-if="grouped" v-model="search" type="search" class="input input-sm input-bordered"
        placeholder="Search all tokens" aria-label="Search all tokens" />
    </div>
    <Loading v-if="loading" :bordered="false" />
    <div v-else-if="failed" role="alert" class="p-3">
      Could not load supply. <button type="button" class="btn btn-sm" @click="pageload(1)">Retry</button>
    </div>
    <p v-else-if="!groups.length" class="p-3">No matching tokens</p>
    <table v-else class="table table-compact">
      <thead class="bg-base-200">
        <tr>
          <th scope="col">Logo</th>
          <th scope="col">Token</th>
          <th scope="col">Amount</th>
          <th scope="col">Info</th>
          <th scope="col">Base</th>
        </tr>
      </thead>
      <tbody v-for="group in groups" :key="group.title">
        <tr v-if="group.title">
          <th scope="rowgroup" colspan="5">{{ group.title }} ({{ group.count }})</th>
        </tr>
        <tr v-for="item in group.rows" :key="item.base" class="hover">
          <td>
            <img v-if="item.logo" :src="item.logo" alt="" class="w-7 h-7" />
          </td>
          <td>{{ item.denom }}</td>
          <td class="tabular-nums">{{ item.amount }}</td>
          <td>{{ item.info }}</td>
          <td>{{ item.base }}</td>
        </tr>
        <tr v-if="group.rows.length < group.count">
          <td colspan="5">
            <button type="button" class="btn btn-sm" @click="visible[group.title] = group.rows.length + limit">
              Show more
            </button>
          </td>
        </tr>
      </tbody>
    </table>
    <PaginationBar
      v-if="!grouped && !failed"
      :key="chain"
      :limit="limit"
      :total="total"
      :callback="pageload"
    />
  </div>
</template>

<route>
    {
      meta: {
        i18n: 'supply',
        order: 17
      }
    }
  </route>
