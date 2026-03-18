<script setup lang="ts">
import { ref } from 'vue'

const isMenuOpen = ref(false)

const navLinks = [
    { name: 'Home', href: '#home' },
    { name: 'About', href: '#about' },
    { name: 'Projects', href: '#projects' },
    { name: 'Contact', href: '#contact' },
]

const toggleMenu = () => {
    isMenuOpen.value = !isMenuOpen.value
}


</script>

<template>
    <nav class="bg-slate-900 shadow-md top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <!-- Logo -->
                <div class="shrink-0">
                    <span class="text-2xl font-bold text-white">Jb.</span>
                </div>

                <!-- Desktop Links -->
                <div class="hidden md:flex space-x-4">
                    <a v-for="link in navLinks" :key="link.name" :href="link.href"
                        class="text-gray-300 hover:text-white px-3 py-2 rounded-md text-sm font-medium">
                        {{ link.name }}
                    </a>
                </div>

                <!-- Mobile Menu Button -->
                <div class="md:hidden">
                    <button @click="toggleMenu" type="button"
                        class="text-gray-300 hover:text-white focus:outline-none focus:ring-2 focus:ring-white">
                        <span v-if="!isMenuOpen">☰</span>
                        <span v-else>✕</span>
                    </button>
                </div>
            </div>

            <!-- Mobile Menu -->
            <div v-if="isMenuOpen" class="md:hidden mt-2 pb-4 space-y-1">
                <a v-for="link in navLinks" :key="link.name" :href="link.href"
                    class="block text-gray-300 hover:text-white px-3 py-2 rounded-md text-sm font-medium">
                    {{ link.name }}
                </a>
                <a href="#contact"
                    class="block w-full text-center bg-blue-500 hover:bg-blue-600 text-white px-4 py-3 rounded-md text-lg font-semibold mt-2">
                    Get in Touch
                </a>
            </div>
        </div>
    </nav>
</template>