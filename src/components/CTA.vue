<template>
  <section class="bg-[#1e1a4d] bg-cover bg-center py-20 px-6 text-center text-white" 
           style="background-image: url('/src/assets/bg-boost-mobile.svg');">
    
    <div class="flex flex-col items-center justify-center gap-6">
      <h2 class="text-3xl md:text-4xl font-bold">
        Boost your links today
      </h2>

      <button class="bg-cyan-400 hover:bg-cyan-300 transition-colors text-white px-10 py-3 rounded-full font-bold text-xl">
        Get Started
      </button>
    </div>
  </section>
</template>

<style scoped>
@media (min-width: 1024px) {
  section {
    background-image: url('/src/assets/bg-boost-desktop.svg') !important;
  }
}
</style>