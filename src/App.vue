<template>
  <div class="app">
    <h1>Konichiwa and have a Great Day!</h1>
    <p>Watashiwa <strong> Crisler Sacpa desu!</strong></p>
    <p>Welcome to my Vue.js + Vite Project!😁</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const message = ref('Hello from Vue.js!')
</script>

<style scoped>
.app {
  max-width: 800px;
  margin: 50px auto;
  padding: 20px;
  text-align: center;
  font-family: Arial, Helvetica, sans-serif;
}

h1 {
  color: #42b883;
  font-size: 2.5rem;
}

p {
  font-size: 1.2rem;
  margin: 10px 0;
}

strong {
  color: #35495e;
}
</style>