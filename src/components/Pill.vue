<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue'

const showPill = ref(false)

const sections = [
    { name: 'Home', href: '#home' },
    { name: 'About', href: '#about' },
    { name: 'Projects', href: '#projects' },
    { name: 'Contact', href: '#contact' },
]

let observer: IntersectionObserver

onMounted(() => {
    const header = document.querySelector('nav')
    if (header) {
        observer = new IntersectionObserver(
            ([entry]) => {
                showPill.value = !entry.isIntersecting
            },
            { threshold: 0 }
        )
        observer.observe(header)
    }
})

onBeforeUnmount(() => {
    if (observer) observer.disconnect()
})
</script>

<template>
    <!-- Horizontal Centered Section Pill -->
    <div v-if="showPill"
        class="fixed top-4 left-1/2 transform -translate-x-1/2 bg-slate-800 text-white rounded-full gap-1 shadow-lg z-50 flex p-2">
        <a v-for="section in sections" :key="section.name" :href="section.href"
            class="flex-1 text-center px-6 py-2 bg-slate-700 rounded-full hover:bg-blue-500 transition-colors text-sm font-medium">
            {{ section.name }}
        </a>
    </div>
</template>