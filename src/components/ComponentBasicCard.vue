<template>
  <Card>
    <div :style="{ fontSize: textSize + 'em' }">
      <ComponentBasicChildCard @decrease-text="textSize -= 0.1" @enlarge-text="textSize += 0.1" />
    </div>
  </Card>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import Card from './Card.vue'
import ComponentBasicChildCard from './ComponentBasicChildCard.vue';

const textSize = ref(1)
</script>

<style lang="scss" scoped></style>
