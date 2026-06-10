<template>
  <div>
    <cardIdee v-for="idee in idees" 
    :key="idee.id"
    :idee="idee"/>
  </div>
</template>

<script setup>
import cardIdee from './components/cardIdee.vue'
const idees =[
  {id:1,titre:'Formation en vue',description:'je veux me former en vue js'},
  {id:2,titre:'Formation en vue',description:'je veux me former en vue js'},
  {id:3,titre:'Formation en vue',description:'je veux me former en vue js'}
]
</script>