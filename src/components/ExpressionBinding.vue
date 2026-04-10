<template>
  <Card>
    <div v-bind="attributes" class="binding-box">
      This div is using v-bind attributes. 
      <br>Expression binding 56 % 2 =
      {{ 56 % 2 === 0 ? 'Even' : 'Odd' }}
    </div>
  </Card>
</template>

<script setup lang="ts">
import Card from './Card.vue'

const attributes = {
  id: 'this-is-an-id',
  class: 'this-is-a-class',
  style:
    'color: blue; padding: 10px; background-color: lightblue; width: 100%; box-sizing: border-box;',
}
</script>

<style scoped>
.binding-box {
  display: block;
  min-width: 0;
}
</style>
