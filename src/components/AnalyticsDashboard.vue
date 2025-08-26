<template>
    <div class="mb-2">
        <h1 class="text-2xl font-semibold tracking-tight">Analytical Panel</h1>
    </div>
    <div class="flex flex-col gap-2">
        <div v-if="loading" class="space-y-6"></div>
        <div v-else class="space-y-6">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
                <Card
                    v-for="(card, index) in analyticsCards"
                    :key="index"
                    :title="card.title"
                    :value="card.value"
                    :change="card.change"
                    :icon="card.icon"
                    :trend="card.trend"
                />
            </div>
        </div>
        <Chart />
    </div>
</template>


<script setup lang="ts">

import Card from './Card.vue'
import Chart  from './Chart.vue'
import {ref, computed, onMounted, onUnmounted} from 'vue'

interface AnalyticsData {
    totalUsers: number
    totalProducts: number
    totalRevenue: number
    activeSessions: number
    revenueByMonth: RevenueByMonth[]
}
interface RevenueByMonth {
    percentage: number
}
interface AnalyticsCardData {
    title: string
    value: string
    change: number
    icon: string
    trend: 'up' | 'down' | 'stable'
}
interface RevenueByMonth {
    month: string
    revenue: number
}

const analyticsData = ref<AnalyticsData | null>(null)
const loading = ref<boolean>(true)

const analyticsCards = computed<AnalyticsCardData[]>(() => {
    if (!analyticsData.value) return []

    const generateChanges = (amount: number): number[] => {
        const changes: number[] = []
        for (let i = 0; i < amount; i++) {
            changes.push(Math.floor(Math.random() * 20) - 10)
        }
        return changes
    } 

    const changes = generateChanges(4)

    const getTrend = (change: number): 'up' | 'down' | 'stable' => {
        if (change > 0) return 'up'
        if (change < 0) return 'down'
        return 'stable'
    }

    return [
        {
            title: 'Total users',
            value: analyticsData.value.totalUsers.toLocaleString(),
            change: changes[0],
            icon:'👽',
            trend: getTrend(changes[0])
        },
        {
            title: 'Total products',
            value: analyticsData.value.totalProducts.toLocaleString(),
            change: changes[1],
            icon:'👽',
            trend: getTrend(changes[1])
        },
        {
            title: 'Total revenue',
            value:`$${analyticsData.value.totalRevenue.toLocaleString()}`,
            change: changes[2],
            icon: '👽',
            trend: getTrend(changes[2])
        },
        {
            title:'Active sessions',
            value: analyticsData.value.activeSessions.toLocaleString(),
            change: changes[3],
            icon:'👽',
            trend: getTrend(changes[3])
        }
]
})


const fetchData = async (): Promise<void> => {
    loading.value = true
    
    try {
    
    analyticsData.value = {
        totalUsers: Math.floor(Math.random() * 10000) + 5000,
        totalProducts: Math.floor(Math.random() * 500) + 200,
        totalRevenue: Math.floor(Math.random() * 1000000) + 500000,
        activeSessions: Math.floor(Math.random() * 1000) + 200,
        revenueByMonth: []
    }
    } catch (error) {
        console.error('Data upload error:', error)
        analyticsData.value = null
    } finally {
        loading.value = false
    }
}

let updateInterval: number | null = null

onMounted(() => {
    fetchData()
    updateInterval = window.setInterval(fetchData, 5000)
})

onUnmounted(() => {
    if (updateInterval) {
        clearInterval(updateInterval)
    }
})
</script>