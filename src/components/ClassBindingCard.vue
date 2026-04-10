<template>
  <Card style="flex-direction: column; align-items: start">
    <span :class="classObject">This is span with isActive class binding</span>
    <div class="*:flex *:gap-x-1">
      <div>
        <input id="is-active" type="checkbox" v-model="classObject['text-green-400']" />
        <label for="is-active">Toggle Active</label>
      </div>
      <div>
        <input id="is-background-yellow" type="checkbox" v-model="classObject['bg-blue-900']" />
        <label for="is-background-yellow">Toggle Background Color</label>
      </div>
    </div>
  </Card>
</template>

<script setup lang="ts">
import { reactive, ref } from 'vue'
import Card from './Card.vue'

const classObject = reactive({
  'text-green-400': true,
  'bg-blue-900': true,
})

</script>

<style scoped></style>
