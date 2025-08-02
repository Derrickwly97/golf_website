<script setup>
import Navbar from '@/Layouts/Navbar.vue';
</script>

<template>
    <div class="min-h-screen bg-white flex justify-center">
        <div class="w-full max-w-6xl bg-white min-h-screen px-4 md:px-10 py-6 md:py-12 shadow-xl">
            <Navbar/>

            <div class="my-6 space-y-3">
                <p class="font-bold">Club Contacts</p>
                <p>
                    Club President: 
                    <a href="tel:0403545861" class="text-blue-600 hover:underline">
                        Daniel Tsagouris - 0403 545 861
                    </a>
                </p>
                <p>
                    Vice President: 
                    <a href="tel:0418355503" class="text-blue-600 hover:underline">
                        Paul Sideris - 0418 355 503
                    </a>
                </p>
                <p>
                    Club Email: 
                    <a href="mailto:hellenicgcsa@gmail.com" class="text-blue-600 hover:underline">
                        hellenicgcsa@gmail.com
                    </a>
                </p>
            </div>
        </div>
    </div>
</template>
