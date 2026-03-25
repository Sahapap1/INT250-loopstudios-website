<script setup>
defineProps({
    menuItems: {
        type: Array,
        required: true,
    },
})
</script>

<template>
    <div
        class="w-full bg-black py-10 flex flex-col items-center md:px-3 md:grid md:grid-rows-2 md:grid-cols-2 md:grid-flow-col ">
        <img class="mb-5 md:col-span-2" src="../assets/logo.svg" alt="">
        <div class="md:flex md:gap-5 md:col-span-2">
            <div v-for="item in menuItems" :key="item.name" class="group text-white my-5">
                <a :href=item.link>{{ item.name }}</a>
                <div class="mx-2 group-hover:border-b group-hover:border-blue-50"></div>
            </div>
        </div>
        <div class="flex gap-5 my-5 md:text-right">
            <img src="../assets/icon-facebook.svg" alt="">
            <img src="../assets/icon-twitter.svg" alt="">
            <img src="../assets/icon-pinterest.svg" alt="">
            <img src="../assets/icon-instagram.svg" alt="">
        </div>
        <p class="text-gray-500 my-5">©2022 Loopstudios. All Rights Reserved</p>
    </div>
</template>

<style scoped></style>
