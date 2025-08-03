<template>
  <h1 class="hello text-green-400 text-5xl">{{ hello }}</h1>
  <div v-html="hello"></div>
  <div :class="classHello" v-html="hello"></div>
  <div :id v-html="hello"></div>
  <button :disabled="buttonDisabled" class="border-2 bg-gray-400 px-2 font-bold">Button 1</button>
</template>

<script setup>
console.info('hello vue')
const classHello = 'text-green-400 text-3xl'
//const id = 'hello'
const hello = '<b>Hello Vue</b>'
const id = 'red'
const buttonDisabled = true
</script>

<style scoped>
#red {
  color: red;
}
</style>
