<template>
  <div>
    <p>{{ count }}</p>
    <button @click="increment" :class="buttonClass">Increment</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

let count = ref(0)
const increment = () => {
  count.value++
}

const buttonClass = 'border-2 bg-gray-400 px-2 py-1 my-2'
</script>

<style lang="scss" scoped></style>
