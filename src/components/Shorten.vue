<script setup>
import { ref } from 'vue'
const links = ref([
  { original: 'https://frontendmentor.io', short: 'https://rel.ink/k4IKyk', copied: false },
  { original: 'https://twitter.com/frontendmentor', short: 'https://rel.ink/gxOXp9', copied: true },
  { original: 'https://linkedin.com/frontend-mentor', short: 'https://rel.ink/gob3X9', copied: false }
])

const newLink = ref('')
const addLink = () => {
  if (newLink.value.trim()) {
    links.value.unshift({
      original: newLink.value,
      short: 'https://rel.ink/' + Math.random().toString(36).substr(2, 6),
      copied: false
    })
    newLink.value = ''
  }
}

const toggleCopy = (index) => {
  links.value.forEach((link, i) => {
    link.copied = (i === index)
  })
}
</script>

<template>
  <div class="px-6 mx-auto max-w-full lg:max-w-3xl -translate-y-1/2 pt-64">
    
    <div 
      class="shorten-banner bg-[#3b3054] p-6 lg:p-8 rounded-lg flex flex-col md:flex-row gap-4 bg-right-top bg-no-repeat"
    >
      <div class="flex-1 flex flex-col">
        <input 
          v-model="newLink"
          type="text" 
          placeholder="Shorten a link here..." 
          class="w-full p-3 rounded-lg focus:outline-none text-base bg-white border-2 border-white text-[#f1c40f] placeholder:text-[#f1c40f]/60" 
          @keyup.enter="addLink"
        />
      </div>
      
      <button 
        @click="addLink"
        class="bg-[#4fbcd2] text-white px-8 py-3 rounded-lg font-bold hover:bg-cyan-300 transition-colors whitespace-nowrap text-sm"
      >
        Shorten It!
      </button>
    </div>

    <div class="mt-6 flex flex-col gap-4">
      <div 
        v-for="(link, index) in links" 
        :key="index"
        class="bg-white p-4 lg:px-6 rounded-lg flex flex-col md:flex-row md:items-center justify-between shadow-sm"
      >
        <span class="border-b md:border-none pb-2 md:pb-0 text-slate-800 font-bold truncate text-sm">
          {{ link.original }}
        </span>
        
        <div class="flex flex-col md:flex-row md:items-center gap-4 mt-2 md:mt-0">
          <span class="text-[#4fbcd2] font-bold text-sm">{{ link.short }}</span>
          
          <button 
            @click="toggleCopy(index)"
            :class="[
              'px-6 py-2 rounded-md font-bold text-white transition-all md:w-24 text-xs',
              link.copied ? 'bg-[#3b3054]' : 'bg-[#4fbcd2] hover:opacity-80'
            ]"
          >
            {{ link.copied ? 'Copy' : 'Copy' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.shorten-banner {
  background-image: url('https://raw.githubusercontent.com/frontendmentor/url-shortening-api-landing-page/main/images/bg-shorten-mobile.svg');
  background-size: 70%;
}

@media (min-width: 768px) {
  .shorten-banner {
    background-image: url('https://raw.githubusercontent.com/frontendmentor/url-shortening-api-landing-page/main/images/bg-shorten-desktop.svg');
    background-size: cover;
  }
}
</style>