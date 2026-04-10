<template>
  <Card>
    <input type="checkbox" :checked="isButtonDisabled" @change="toggleDisabled"/>
    <button :disabled="isButtonDisabled" style="width: min-content; height: fit-content;">
      {{ isButtonDisabled ? 'Disabled' : 'Enabled' }}
    </button>
  </Card>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import Card from './Card.vue';

const isButtonDisabled = ref(true)

function toggleDisabled() {
  isButtonDisabled.value = !isButtonDisabled.value
}
</script>

<style scoped></style>
