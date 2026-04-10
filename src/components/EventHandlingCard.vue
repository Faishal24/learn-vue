<template>
  <Card class="flex-col">
    <div class="bg-sky-900 rounded-lg p-4" @click="handleClick('Background clicked')">
      <p>Click the background</p>
      <button @click.stop="handleClick('Hello, Vue!')">Stop propagation button</button>
    </div>
    <div>
      <p>Press shift + enter while focused on the input</p>
      <input
        type="text"
        @keyup.shift.enter="handleSubmit"
        placeholder="here"
      />
    </div>
  </Card>
</template>

<script setup lang="ts">
import Card from './Card.vue'

function handleClick(greeting: string) {
  alert(greeting)
}

function handleSubmit() {
  alert('Key pressed!')
}
</script>

<style lang="scss" scoped></style>
