<template>
  <div>
    <button :class="buttonClass" @click="increment">Increment {{ counter }}</button><br />
    <input placeholder="First Name" type="text" id="firstName" /> <br />
    <input placeholder="Last Name" type="text" id="lastName" /> <br />
    <button :class="buttonClass" @click="sayHello">Say Hello</button>
  </div>
  <h1>Hello, {{ fullName }}</h1>
</template>

<script setup>
import { reactive, ref, computed } from 'vue'
const person = reactive({
  firstName: '',
  lastName: '',
})
const buttonClass =
  'text-white bg-blue-700 hover:bg-blue-800 focus:ring-4 focus:ring-blue-300 font-medium rounded-lg text-sm px-5 py-2.5 me-2 mb-2 dark:bg-blue-600 dark:hover:bg-blue-700 focus:outline-none dark:focus:ring-blue-800 text-lg my-5'
function sayHello() {
  person.firstName = document.getElementById('firstName').value
  person.lastName = document.getElementById('lastName').value
}

const fullName = computed((oldValue) => {
  console.log('FullName called')
  console.log(`oldValue: ${oldValue}`)
  return `${person.firstName} ${person.lastName}`
})

const counter = ref(0)
function increment() {
  console.log('increment called')
  counter.value++
}
</script>

<style lang="scss" scoped></style>
