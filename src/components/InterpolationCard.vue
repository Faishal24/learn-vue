<template>
  <Card>
    <div :id="idAttribute">
      <p>Using text interpolation: {{ rawHtml }}</p>
      <p>Using v-html directive: <span v-html="rawHtml"></span></p>
    </div>
  </Card>
</template>

<script setup lang="ts">
import Card from './Card.vue'

const rawHtml = `<span style="color: red">Red alert.</span>`
const idAttribute = 'test'
</script>

<style scoped></style>
