<script setup>
import { ref } from 'vue'

defineProps({
    menuItems: {
        type: Array,
        required: true,
    }
})

const isMenuOpen = ref(false)
</script>

<template>
    <section class="relative min-h-[50vh] md:min-h-[60vh] flex flex-col bg-[url(assets/mobile/image-hero.jpg)] bg-no-repeat bg-cover bg-top md:bg-[url(assets/desktop/image-hero.jpg)]">
        
        <div class="container max-w-6xl mx-auto px-6 py-12 relative z-50">
            <nav class="flex items-center justify-between font-bold text-white">
                <img src="../assets/logo.svg" alt="Loopstudio Logo" 
                     class="w-32 transition-opacity duration-300"
                     :class="isMenuOpen ? 'opacity-0 pointer-events-none' : 'opacity-100'">
                
                <div class="hidden h-10 font-sans md:flex md:space-x-8">
                    <div v-for="item in menuItems" :key="item.name" class="group">
                        <a :href="item.link">{{ item.name }}</a>
                        <div class="mx-2 group-hover:border-b group-hover:border-blue-50"></div>
                    </div>
                </div>

                <button @click="isMenuOpen = !isMenuOpen" class="md:hidden focus:outline-none relative w-6 h-6">
                    <img src="../assets/icon-hamburger.svg" alt="Open Menu" 
                         class="absolute inset-0 transition-all duration-300 transform origin-center"
                         :class="isMenuOpen ? 'opacity-0 rotate-90 scale-50' : 'opacity-100 rotate-0 scale-100'" />
                    <img src="../assets/icon-close.svg" alt="Close Menu" 
                         class="absolute inset-0 transition-all duration-300 transform origin-center"
                         :class="isMenuOpen ? 'opacity-100 rotate-0 scale-100' : 'opacity-0 -rotate-90 scale-50'" />
                </button>
            </nav>
        </div>

        <Transition name="fade">
            <div v-if="isMenuOpen" class="absolute inset-0 bg-black z-40 flex flex-col justify-center px-6 space-y-6 md:hidden">
                <div v-for="item in menuItems" :key="item.name">
                    <a :href="item.link" class="text-white text-2xl font-light uppercase tracking-widest hover:text-gray-400">
                        {{ item.name }}
                    </a>
                </div>
            </div>
        </Transition>

        <div class="container max-w-6xl mx-auto px-6 flex-1 flex items-center relative z-30">
            <div class="max-w-2xl p-8 md:p-10 font-sans font-thin tracking-wider text-4xl text-white uppercase border-2 mb-20 leading-tight md:text-7xl md:text-left ">
                Immersive <br> Experiences <br> that Deliver
            </div>
        </div>

     </section>
</template>

<style scoped>

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>