<script setup>
import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import Shorten from './components/Shorten.vue'
import CTA from './components/CTA.vue'
import Footer from './components/Footer.vue'
</script>

<template>
  <div class="font-sans text-slate-900 overflow-x-hidden">
    <Navbar />
    <main>
      <Hero />
      <section class="bg-gray-100">
        <Shorten />
      </section>
      <CTA />
    </main>
    <Footer />
  </div>
</template>

<style>
@import "tailwindcss";
body { margin: 0; }
</style>