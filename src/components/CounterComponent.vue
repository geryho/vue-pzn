<template>
  <div>
    <p>My name is : {{ counter.name }} Counter : {{ counter.count }}</p>
    <button @click="increment" :class="buttonClass">Increment</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

//ref bisa untuk tipe data primitif, object dan array
let counter = ref({
  name: 'Gery',
  count: 0,
})
const increment = () => {
  counter.value.count++
}

const buttonClass =
  'text-white bg-blue-700 hover:bg-blue-800 focus:ring-4 focus:ring-blue-300 font-medium rounded-lg text-sm px-5 py-2.5 me-2 mb-2 dark:bg-blue-600 dark:hover:bg-blue-700 focus:outline-none dark:focus:ring-blue-800 text-lg my-5'
</script>

<style lang="scss" scoped></style>
