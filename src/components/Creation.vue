<script setup>
defineProps({
    creationItems: {
        type: Array,
        required: true,
    },
})
</script>

<template>
    <section>
        <div class="container max-w-6xl mx-auto my-32 px-6 text-gray-800 md:px-0">
            <div class="flex justify-center md:justify-between mb-5">
                <p class="text-4xl text-center uppercase md:text-left md:text-5xl">OUR CREATIONS</p>
                <button
                    class="hidden md:block px-10 py-2 my-0 font-bold tracking-widest uppercase border-2 border-black hover:bg-black hover:text-white">SEE
                    ALL</button>
            </div>
            <!-- items container -->
            <div
                class="flex flex-col space-y-6 w-full text-2xl text-white uppercase md:grid md:space-y-0 md:gap-8 md:grid-cols-4">
            
                <!-- creations card -->
                <div class="relative overflow-hidden group" v-for="item in creationItems" :key="item.name">
                    <img class="hidden w-full transition duration-200 md:block group-hover:scale-110"
                        :src="item.desktopImg" alt="">
                    <img class="md:hidden w-full" :src="item.mobileImg" alt="">
                    <!-- Gradient Overlay -->
                    <div class="absolute top-0 bottom-0 right-0 left-0 bg-linear-to-b from-transparent to-gray-800 group-hover:from-gray-200 group-hover:to-gray-50 group-hover:opacity-50 transition duration-200">
                    </div>
                    <!-- title -->
                    <h5 class="absolute px-6 md:px-10 w-52 bottom-4 md:bottom-8 transition duration-200 group-hover:scale-110 group-hover:text-black text-white">{{ item.title }}</h5>
                </div>
            </div>
            <div class="container flex justify-center mt-5 md:hidden">
                <button class="w-full md:hidden px-10 py-2 my-0 font-bold tracking-widest uppercase border-2 border-black hover:bg-black hover:text-white">SEE ALL</button>
            </div>
        </div>
    </section>
</template>

<style scoped></style>
