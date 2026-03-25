<script setup>
import Creation from './components/Creation.vue';
import Feature from './components/Feature.vue';
import Footer from './components/Footer.vue';
import Navbar from './components/Navbar.vue';

import deepEarthDesktop from "./assets/desktop/image-deep-earth.jpg"
import deepEarthMobile from "./assets/mobile/image-deep-earth.jpg"

import nightArcadeDesktop from "./assets/desktop/image-night-arcade.jpg"
import nightArcadeMobile from "./assets/mobile/image-night-arcade.jpg"

import soccerTeamDesktop from "./assets/desktop/image-soccer-team.jpg"
import soccerTeamMobile from "./assets/mobile/image-soccer-team.jpg"

import gridDesktop from "./assets/desktop/image-grid.jpg"
import gridMobile from "./assets/mobile/image-grid.jpg"

import fromAboveDesktop from "./assets/desktop/image-from-above.jpg"
import fromAboveMobile from "./assets/mobile/image-from-above.jpg"

import pocketDesktop from "./assets/desktop/image-pocket-borealis.jpg"
import pocketMobile from "./assets/mobile/image-pocket-borealis.jpg"

import curiosityDesktop from "./assets/desktop/image-curiosity.jpg"
import curiosityMobile from "./assets/mobile/image-curiosity.jpg"

import fisheyeDesktop from "./assets/desktop/image-fisheye.jpg"
import fisheyeMobile from "./assets/mobile/image-fisheye.jpg"


import { ref } from "vue";

// Menu: About, Careers, Events, Products, Supports
const menuItems = ref([
    { name: "Abouts", link: "#" },
    { name: "Careers", link: "#" },
    { name: "Events", link: "#" },
    { name: "Products", link: "#" },
    { name: "Supports", link: "#" },
])

// Creations cards

const creationsItems = ref([
    {
        title: "DEEP EARTH",
        desktopImg: deepEarthDesktop,
        mobileImg: deepEarthMobile
    },
    {
        title: "NIGHT ARCADE",
        desktopImg: nightArcadeDesktop,
        mobileImg: nightArcadeMobile
    },
    {
        title: "SOCCER TEAM VR",
        desktopImg: soccerTeamDesktop,
        mobileImg: soccerTeamMobile
    },
    {
        title: "THE GRID",
        desktopImg: gridDesktop,
        mobileImg: gridMobile
    },
    {
        title: "FROM UP ABOVE VR",
        desktopImg: fromAboveDesktop,
        mobileImg: fromAboveMobile
    },
    {
        title: "POCKET BOREALIS",
        desktopImg: pocketDesktop,
        mobileImg: pocketMobile
    },
    {
        title: "THE CURIOSITY",
        desktopImg: curiosityDesktop,
        mobileImg: curiosityMobile
    },
    {
        title: "MAKE IT FISHEYE",
        desktopImg: fisheyeDesktop,
        mobileImg: fisheyeMobile
    },
])
</script>

<template>
    <Navbar :menu-items="menuItems" />

    <Feature />
    <Creation :creationItems="creationsItems" />
    <Footer :menu-items="menuItems"/>
</template>

<style scoped></style>
