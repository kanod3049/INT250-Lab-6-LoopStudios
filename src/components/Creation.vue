<script setup>

const creations = [
  { id: 1, title: 'Deep Earth', img: 'image-deep-earth.jpg' },
  { id: 2, title: 'Night Arcade', img: 'image-night-arcade.jpg' },
  { id: 3, title: 'Soccer Team VR', img: 'image-soccer-team.jpg' },
  { id: 4, title: 'The Grid', img: 'image-grid.jpg' },
  { id: 5, title: 'From Up Above VR', img: 'image-from-above.jpg' },
  { id: 6, title: 'Pocket Borealis', img: 'image-pocket-borealis.jpg' },
  { id: 7, title: 'The Curiosity', img: 'image-curiosity.jpg' },
  { id: 8, title: 'Make It Fisheye', img: 'image-fisheye.jpg' }
]

const getImgPath = (filename) => new URL(`../assets/desktop/${filename}`, import.meta.url).href
</script>

<template>
  <section class="bg-white">
    <div class="container max-w-6xl mx-auto my-32 px-6 sm:px-0 lg:px-10">
      
      <div class="flex justify-center md:justify-between items-center mb-16">
        <h2 class="text-4xl font-light uppercase md:text-5xl text-center md:text-left">Our Creations</h2>
        <button class="hidden md:block px-10 py-2 border-2 border-black font-bold tracking-widest uppercase hover:bg-black hover:text-white transition duration-300">
          See All
        </button>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-4 gap-6 md:gap-8">
        <div v-for="item in creations" :key="item.id" class="group relative overflow-hidden cursor-pointer h-32 md:h-[450px]">
          <img :src="getImgPath(item.img)" :alt="item.title" class="w-full h-full object-cover group-hover:scale-110 transition duration-500" />
          
          <div class="absolute inset-0 bg-gradient-to-b from-transparent to-black/70 group-hover:from-white/50 group-hover:to-white/80 transition duration-300"></div>
          
          <h3 class="absolute bottom-4 left-4 md:bottom-8 md:left-8 text-2xl text-white uppercase w-32 group-hover:text-black transition duration-300 font-light leading-none">
            {{ item.title }}
          </h3>
        </div>
      </div>

      <div class="flex justify-center mt-10 md:hidden">
        <button class="w-full px-10 py-3 border-2 border-black font-bold tracking-widest uppercase hover:bg-black hover:text-white transition duration-300">
          See All
        </button>
      </div>

    </div>
  </section>
</template>