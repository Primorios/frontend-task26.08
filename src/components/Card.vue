<template>
    <div 
        class="bg-white p-6 rounded-xl shadow-sm border border-gray-100 hover:shadow-md cursor-pointer transition-shadow"
    >
    <div class="flex items-start justify-between mb-4">
        <div 
            class="text-2xl p-2 rounded-lg"
            :class="iconClasses"
        >
            {{ icon }}
        </div>
        <div 
            class="text-sm font-medium px-2 py-1 rounded-full"
            :class="changeClasses"
        >
            {{ trendArrow }} {{ Math.abs(change) }}%
        </div>
    </div>
    <p class="text-gray-600 text-sm font-medium mb-2">{{ title }}</p>
    <div class="text-2xl font-bold text-gray-800 mb-2">{{ value }}</div>
    </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

interface Props {
    title: string
    value: string
    change: number
    icon: string
    trend: 'up' | 'down' | 'stable'
}
const props = defineProps<Props>()

const trendArrow = computed<string>(() => {
    switch (props.trend) {
        case 'up': return '↑'
        case 'down': return '↓'
        default: return '→'
    }
})

const changeClasses = computed<string>(() => {
    if (props.change > 0) return 'bg-green-100 text-green-700'
    if (props.change < 0) return 'bg-red-100 text-red-700'
    return 'bg-gray-100 text-gray-700'
})

const iconClasses = computed<string>(() => {
    switch (props.trend) {
        case 'up': return 'bg-green-100 text-green-600'
        case 'down': return 'bg-red-100 text-red-600'
        default: return 'bg-gray-100 text-gray-600'
    }
})
</script>

<style scoped>
.transition-shadow {
    transition: box-shadow 0.2s ease-in-out, transform 0.2s ease-in-out;
}
.hover\:shadow-md:hover {
    transform: translateY(-2px);
}
</style>
