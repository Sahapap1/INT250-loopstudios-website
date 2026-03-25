<script setup>
import { ref } from "vue"

const isMenuOpen = ref(false)

defineProps({
    menuItems: {
        type: Array,
        required: true,
    },
})
</script>

<template>
    <!-- Hero section -->
    <section
        class="bg-[url(assets/mobile/image-hero.jpg)] bg-no-repeat bg-cover md:bg-[url(assets/desktop/image-hero.jpg)] md:bg-no-repeat md:bg-cover bg-position-[center_top_-90px] md:bg-left">
        <div class="container max-w-6xl mx-auto px-6 py-12">
            <nav class="flex items-center justify-between font-bold text-white">

                <img src="../assets//logo.svg" alt="Loopstudios Logo">
                <!-- Menu -->
                <div class="hidden h-10 font-sans md:flex md:space-x-8">
                    <div v-for="item in menuItems" :key="item.name" class="group">
                        <a :href=item.link>{{ item.name }}</a>
                        <div class="mx-2 group-hover:border-b group-hover:border-blue-50"></div>
                    </div>
                </div>

                <div class="md:hidden">
                    <i class="fa-solid fa-bars" @click="isMenuOpen = true"></i>
                </div>

                <div class="fixed top-0 right-0 h-screen w-full pt-5 bg-black text-white transform transition-transform duration-300"
                    :class="isMenuOpen ? 'translate-x-0' : 'translate-x-full'">

                    <button @click="isMenuOpen = false" class="p-4 right-0 absolute"><img src="../assets/icon-close.svg" alt=""></button>

                    <ul class="p-6 px-10 space-y-4 mt-15 font-light">
                        <li v-for="item in menuItems" :key="item.name">
                            <a :href="item.link">{{ item.name }}</a>
                        </li>
                    </ul>

                </div>
            </nav>

            <!-- Hero Headline Text Box -->
            <div class="mx-2 group border-2 p-2 my-35 border-white max-w-sm">
                <p class="text-white text-5xl font-light group-hover:border-blue-50">IMPRESSIVE
                    EXPERIENCES THAT DELIVER</p>
                    <div class="h-1 w-0 mx-2 mt-2 transition-all duration-500 bg-blue-50 group-hover:w-30"></div>
            </div>



        </div>
    </section>
</template>

<style scoped></style>
