<template>
  <section class="w-full space-y-6">
    <div ref="chartRef" class="relative h-80 rounded-2xl border p-4">
      <h3 class="mb-3 text-lg font-medium">Revenue by month</h3>
      <div class="relative h-[calc(100%-1.7rem)]">
        <svg :viewBox="`0 0 ${width} ${height}`" preserveAspectRatio="none" class="h-full w-full">
          <line :x1="m" :y1="height - m" :x2="width - m" :y2="height - m" stroke="currentColor" stroke-opacity="0.2" />
          <line :x1="m" :y1="m" :x2="m" :y2="height - m" stroke="currentColor" stroke-opacity="0.2" />
          <g v-for="(pt, i) in (data?.revenueByMonth || [])" :key="pt.month">
            <rect
              :x="x(i)"
              :y="y(pt.revenue)"
              :width="barW"
              :height="height - m - y(pt.revenue)"
              rx="8"
              class="fill-gray-300 hover:fill-gray-400 transition-[height] duration-500"
              @mouseenter="onBarEnter(i, pt)"
              @mousemove="onBarMove"
              @mouseleave="onBarLeave"
            />
            <text :x="x(i) + barW/2" :y="height - m + 16" text-anchor="middle" class="text-[10px] fill-gray-500">
              {{ shortMonth(pt.month) }}
            </text>
          </g>
        </svg>

        <div
          v-if="tooltip.visible"
          class="pointer-events-none absolute z-10 rounded-xl border bg-white px-3 py-2 text-xs shadow"
          :style="{ left: tooltip.x + 'px', top: tooltip.y + 'px' }"
        >
          <div class="font-medium">{{ tooltip.data?.month }}</div>
          <div class="text-gray-600">{{ currency(tooltip.data?.revenue || 0) }}</div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { computed, onMounted, onUnmounted, reactive, ref } from 'vue'

export interface AnalyticsData {
  totalUsers: number
  totalProducts: number
  totalRevenue: number
  activeSessions: number
  revenueByMonth: Array<{ month: string; revenue: number }>
}

const loading = ref(true)
const data = ref<AnalyticsData | null>(null)
const prevData = ref<AnalyticsData | null>(null)
const error = ref<string | null>(null)

const width = 800
const height = 260
const m = 32
const barGap = 18
const chartRef = ref<HTMLElement | null>(null)

const barCount = computed(() => data.value?.revenueByMonth.length || 0)
const plotW = computed(() => width - m * 2)
const barW = computed(() => (barCount.value > 0 ? (plotW.value - barGap * (barCount.value - 1)) / barCount.value : 0))

function x(i: number) {
  return m + i * (barW.value + barGap)
}

const maxY = computed(() => Math.max(1, ...(data.value?.revenueByMonth.map((d) => d.revenue) || [1])))
function y(v: number) {
  const scale = (height - m * 2) / maxY.value
  return height - m - v * scale
}

const tooltip = reactive<{ visible: boolean; x: number; y: number; data: { month: string; revenue: number } | null }>({
  visible: false,
  x: 0,
  y: 0,
  data: null,
})

function onBarEnter(i: number, pt: { month: string; revenue: number }) {
  tooltip.visible = true
  tooltip.data = pt
}
function onBarMove(e: MouseEvent) {
  const host = chartRef.value?.getBoundingClientRect()
  if (!host) return
  tooltip.x = e.clientX - host.left + 12
  tooltip.y = e.clientY - host.top - 12
}
function onBarLeave() {
  tooltip.visible = false
}

function currency(n: number) {
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }).format(n)
}
function shortMonth(mo: string) {
  return mo.slice(0, 3)
}

let intervalId: number | null = null

function fetchData(initial = false) {
  loading.value = true
  error.value = null
  const delay = initial ? 300 : 600
  window.setTimeout(() => {
    const newData = generateMockData(initial ? undefined : data.value || undefined)
    prevData.value = data.value
    data.value = newData
    loading.value = false
  }, delay)
}

function startRealtime() {
  stopRealtime()
  intervalId = window.setInterval(() => {
    const next = generateMockData(data.value || undefined, true)
    prevData.value = data.value
    data.value = next
  }, 5000) as unknown as number
}
function stopRealtime() {
  if (intervalId) {
    clearInterval(intervalId)
    intervalId = null
  }
}

onMounted(() => {
  fetchData(true)
  startRealtime()
})

onUnmounted(() => {
  stopRealtime()
})

// Data generator
function generateMockData(base?: AnalyticsData | undefined, soft = false): AnalyticsData {
  const months = ['January','February','March','April','May','June','July','August','September','October','November','December']

  function jitter(val: number, pct = 0.08) {
    const d = val * pct
    return Math.max(0, Math.round(val + (Math.random() * 2 - 1) * d))
  }

  if (!base) {
    const startRevenue = 120_000
    const revs = Array.from({ length: 8 }, (_, i) => ({
      month: months[i],
      revenue: Math.round(startRevenue * (1 + i * 0.05 + Math.random() * 0.1)),
    }))
    return {
      totalUsers: 48_520,
      totalProducts: 1_264,
      totalRevenue: revs.reduce((s, r) => s + r.revenue, 0),
      activeSessions: 1_238,
      revenueByMonth: revs,
    }
  }

  const totalUsers = soft ? jitter(base.totalUsers, 0.01) : jitter(base.totalUsers, 0.03)
  const totalProducts = soft ? jitter(base.totalProducts, 0.005) : jitter(base.totalProducts, 0.02)
  const activeSessions = soft ? jitter(base.activeSessions, 0.05) : jitter(base.activeSessions, 0.1)

  let revenueByMonth = base.revenueByMonth.slice()
  if (soft) {
    revenueByMonth = revenueByMonth.map((r) => ({ ...r, revenue: jitter(r.revenue, 0.06) }))
  } else {
    const monthsArr = ['January','February','March','April','May','June','July','August','September','October','November','December']
    const nextIndex = (monthsArr.indexOf(revenueByMonth[revenueByMonth.length - 1].month) + 1) % monthsArr.length
    const last = revenueByMonth[revenueByMonth.length - 1].revenue
    const next = Math.round(last * (1 + (Math.random() * 0.1 - 0.02)))
    revenueByMonth = [...revenueByMonth.slice(1), { month: monthsArr[nextIndex], revenue: next }]
  }
  const totalRevenue = revenueByMonth.reduce((s, r) => s + r.revenue, 0)

  return { totalUsers, totalProducts, totalRevenue, activeSessions, revenueByMonth }
}
</script>

<style scoped>
svg rect { transition-property: height, y, fill; transition-duration: 500ms; }
</style>
