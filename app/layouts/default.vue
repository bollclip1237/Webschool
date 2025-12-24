<template>
  <div class="layout">
    <Navbar />
    <main>
      <NuxtPage />
    </main>
  </div>
</template>

<script setup>
import Navbar from '~/components/Navbar.vue'
</script>

<style scoped>
.layout {
  background-color: rgb(255, 255, 255);
  color: white;
  min-height: 100vh;
  font-family: 'Prompt', sans-serif;
}
main {
  padding: 2rem;
}
</style>
