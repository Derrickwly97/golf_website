<template>
    <header class="flex items-center justify-between py-2">
        <!-- Logo -->
        <div class="flex items-center font-bold text-xl md:text-2xl space-x-2">
            <span>Golf&nbsp;Club&nbsp;of&nbsp;South</span>
            <span>Australia</span>
        </div>
        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center space-x-8">
            <a :href="route('contact-us')" class="hover:underline">Contact Us</a>
            <a href="#" class="hover:underline">Photos</a>
            <a href="#" class="hover:underline">Programs</a>
            <a :href="route('home')" class="hover:underline">Home</a>
        </nav>
        <!-- Mobile Hamburger -->
        <button
            @click="toggleMenu"
            class="md:hidden flex flex-col justify-center items-center w-7 h-7 focus:outline-none relative z-50"
            aria-label="Open menu"
        >
            <span
            :class="[
                'block h-0.5 w-6 bg-black my-0.5 rounded transition-all duration-300',
                menuOpen ? 'rotate-45 translate-y-1.5' : ''
            ]"
            ></span>
            <span
            :class="[
                'block h-0.5 w-6 bg-black my-0.5 rounded transition-all duration-300',
                menuOpen ? 'opacity-0' : ''
            ]"
            ></span>
            <span
            :class="[
                'block h-0.5 w-6 bg-black my-0.5 rounded transition-all duration-300',
                menuOpen ? '-rotate-45 -translate-y-1.5' : ''
            ]"
            ></span>
        </button>
        <!-- Mobile Sidebar -->
        <transition name="slide">
            <aside
            v-if="menuOpen"
            class="fixed top-0 right-0 h-full w-64 bg-white shadow-lg z-40 flex flex-col py-10 px-8 space-y-8"
            >
            <a :href="route('contact-us')" class="text-lg font-medium hover:underline" @click="toggleMenu">Contact Us</a>
            <a href="#" class="text-lg font-medium hover:underline" @click="toggleMenu">Photos</a>
            <a href="#" class="text-lg font-medium hover:underline" @click="toggleMenu">Programs</a>
            <a :href="route('home')" class="text-lg font-medium hover:underline" @click="toggleMenu">Home</a>
            </aside>
        </transition>
        <!-- Overlay for sidebar -->
        <div
            v-if="menuOpen"
            class="fixed inset-0 bg-black bg-opacity-30 z-30"
            @click="toggleMenu"
        ></div>
    </header>

    <!-- Main Image -->
    <div class="my-6">
        <img src="/images/main.jpg" alt="main" class="w-full rounded-lg object-cover max-h-[360px] sm:max-h-[420px]" />
    </div>
</template>

<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)
function toggleMenu() {
  menuOpen.value = !menuOpen.value
}
</script>

<style>
.slide-enter-active, .slide-leave-active {
  transition: all 0.3s;
}
.slide-enter-from {
  transform: translateX(100%);
  opacity: 0;
}
.slide-enter-to {
  transform: translateX(0%);
  opacity: 1;
}
.slide-leave-from {
  transform: translateX(0%);
  opacity: 1;
}
.slide-leave-to {
  transform: translateX(100%);
  opacity: 0;
}
</style>