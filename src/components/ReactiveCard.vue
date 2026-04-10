<template>
  <Card>
    <div>
      <p>Reactive state: {{ state.number }}</p>
      <p>Reactive text: {{ state.text }}</p>
      <button @click="state.number++" style="margin-right: 1em">Increment Number</button>
      <button @click="state.text += '!'">Add Exclamation</button>
    </div>
  </Card>
</template>

<script setup lang="ts">
import { reactive } from 'vue'
import Card from './Card.vue'

const state = reactive({
  number: 0,
  text: 'Hello',
})
</script>

<style scoped></style>
