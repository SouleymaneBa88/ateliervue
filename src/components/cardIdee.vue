<template>
  <div class="container">
  <div class="card">
    <span>{{ count }}</span>
    <h1>{{ idee.titre }}</h1>
    <p>{{ idee.description }}</p>
    <button @click="increment">voter</button>
  </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
defineProps({
  idee: {
    type: String,
    required: true
  }
})
const count =ref(1)
console.log(count.value)
function increment(){
  count.value++
}
</script>

<style scoped>
.container {
  display: inline-flex;
  gap: 5px;
  margin-left: 10vw;
  flex-wrap: wrap;
  padding: 15px;
}

.card {
  width: 80%;
  padding: 20px;
  border-radius: 15px;
  background: white;
  text-align: center;
  box-shadow: 0 10px 25px rgba(0,0,0,0.1);
  transition: 0.3s;
}
</style>