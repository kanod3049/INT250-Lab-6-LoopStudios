<script setup>
import Navbar from './components/Navbar.vue';
import Feature from './components/Feature.vue';
import Creation from './components/Creation.vue';
import Footer from './components/Footer.vue';
import { ref } from "vue";

const menuItems = ref([
  { name: "About", link: "#"},
  { name: "Careers", link: "#"},
  { name: "Events", link: "#"},
  { name: "Products", link: "#"},
  { name: "Support", link: "#"},
])
</script>

<template>
  <main class="font-sans antialiased text-gray-900">
    <Navbar :menu-items="menuItems" />
    <Feature />
    <Creation />
    <Footer :menu-items="menuItems" />
  </main>
</template>

<style scoped>
</style>