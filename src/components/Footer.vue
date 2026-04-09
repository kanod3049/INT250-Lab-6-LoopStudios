<script setup>
defineProps({
    menuItems: {
        type: Array,
        required: true,
    }
})
</script>

<template>
  <footer class="bg-black pt-10 pb-22">
    <div class="container max-w-6xl mx-auto px-6 md:px-0 flex flex-col md:flex-row justify-between items-center text-white space-y-8 md:space-y-0">
      
      <div class="flex flex-col items-center md:items-start space-y-6 mx-2">
        <img src="../assets/logo.svg" alt="Loopstudios" class="w-40" />
        
        <div class="flex flex-col md:flex-row space-y-4 md:space-y-0 md:space-x-8 font-bold text-center">
          <div v-for="item in menuItems" :key="item.name" class="group relative">
            <a :href="item.link" class="hover:text-gray-300">{{ item.name }}</a>
            <div class="absolute bottom-0 left-1/4 w-1/2 border-b-2 border-transparent group-hover:border-white transition-all"></div>
          </div>
        </div>
      </div>

      <div class="flex flex-col items-center md:items-start space-y-6">
        <div class="flex space-x-4">
          <a href="#" class="group relative">
            <img src="../assets/icon-facebook.svg" alt="Facebook" />
            <div class="absolute -bottom-2 left-0 w-full border-b-2 border-transparent group-hover:border-white transition-all"></div>
          </a>
          <a href="#" class="group relative">
            <img src="../assets/icon-twitter.svg" alt="Twitter" class="translate-y-0.5"/>
            <div class="absolute -bottom-2 left-0 w-full border-b-2 border-transparent group-hover:border-white transition-all"></div>
          </a>
          <a href="#" class="group relative">
            <img src="../assets/icon-pinterest.svg" alt="Pinterest" />
            <div class="absolute -bottom-2 left-0 w-full border-b-2 border-transparent group-hover:border-white transition-all"></div>
          </a>
          <a href="#" class="group relative">
            <img src="../assets/icon-instagram.svg" alt="Instagram" />
            <div class="absolute -bottom-2 left-0 w-full border-b-2 border-transparent group-hover:border-white transition-all"></div>
          </a>
        </div>
        <p class="text-gray-500 font-bold">© 2026 Loopstudios. All rights reserved.</p>
      </div>

    </div>
  </footer>
</template>