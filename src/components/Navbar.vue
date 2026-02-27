<script setup>
import { ref } from 'vue'
const isOpen = ref(false)
</script>

<template>
  <nav class="flex items-center justify-between p-6">
    <div class="flex items-center gap-8">
      <img src="../assets/logo.svg" alt="logo" /> <div class="hidden lg:flex gap-6 text-gray-400 font-bold">
        <a href="#" class="hover:text-black">Features</a>
        <a href="#" class="hover:text-black">Pricing</a>
        <a href="#" class="hover:text-black">Resources</a>
      </div>
    </div>

    <div class="hidden lg:flex items-center gap-6">
      <button class="text-gray-400 font-bold">Login</button>
      <button class="bg-cyan-400 text-white px-6 py-2 rounded-full font-bold">Sign Up</button>
    </div>

    <button @click="isOpen = !isOpen" class="lg:hidden text-gray-400">
      <span v-if="!isOpen">☰</span>
      <span v-else>✕</span> </button>

    <div v-if="isOpen" class="absolute top-20 left-6 right-6 bg-purple-900 rounded-lg p-8 flex flex-col items-center gap-6 lg:hidden text-white font-bold">
      <a href="#">Features</a>
      <a href="#">Pricing</a>
      <a href="#">Resources</a>
      <hr class="w-full border-gray-500" />
      <button>Login</button>
      <button class="w-full bg-cyan-400 py-3 rounded-full">Sign Up</button>
    </div>
  </nav>
</template>