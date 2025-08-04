<template>
  <div>
    <h1 id="count">Counter {{ counter.name }} : {{ counter.count }}</h1>
    <button @click="increment" :class="buttonClass">Increment</button>
  </div>
</template>

<script setup>
import { nextTick, ref } from 'vue'

//ref bisa untuk tipe data primitif, object dan array
let counter = ref({
  name: 'Gery',
  count: 0,
})
async function increment() {
  console.log(`increment counter:${counter.value.count}`)
  counter.value = {
    name: counter.value.name,
    count: counter.value.count + 1,
  }
  counter.value.count++
  counter.value.count++
  counter.value.count++
  counter.value.count++
  counter.value.count++
  counter.value.count++
  await nextTick()
  console.log('increment count after nextTick')
}

const buttonClass =
  'text-white bg-blue-700 hover:bg-blue-800 focus:ring-4 focus:ring-blue-300 font-medium rounded-lg text-sm px-5 py-2.5 me-2 mb-2 dark:bg-blue-600 dark:hover:bg-blue-700 focus:outline-none dark:focus:ring-blue-800 text-lg my-5'
</script>

<style lang="scss" scoped></style>
