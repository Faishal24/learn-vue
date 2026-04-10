<template>
  <Card>
    <div>
      <button @click="toggleShow">{{ show ? 'Hide' : 'Show' }}</button>
      <div v-show="show">This is a conditional using v-show.</div>
      <div v-if="show">v-if: This content is conditionally rendered.</div>
      <div v-else>v-else: This content is displayed when the condition is false.</div>
    </div>
  </Card>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import Card from './Card.vue'

const show = ref(false)
function toggleShow() {
  show.value = !show.value
}
</script>

<style scoped></style>
