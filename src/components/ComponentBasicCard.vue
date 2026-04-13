<template>
  <Card>
    <div :style="{ fontSize: textSize + 'em' }">
      <ComponentBasicChildCard @decrease-text="textSize -= 0.1" @enlarge-text="textSize += 0.1" />
      <p class="text-lg font-black">Looping Desc</p>
      <ComponentBasicDescChildCard
        v-for="description in descriptions"
        :key="description"
        :desc="description"
      />
    </div>
  </Card>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import Card from './Card.vue'
import ComponentBasicChildCard from './ComponentBasicChildCard.vue'
import ComponentBasicDescChildCard from './ComponentBasicDescChildCard.vue'

const textSize = ref(1)
const descriptions = [
  'Lorem ipsum dolor sit amet.',
  'Lorem ipsum dolor sit amet, consectetur adipisicing elit. Tempora, amet?',
  'Lorem ipsum dolor sit amet consectetur adipisicing.',
]
</script>

<style lang="scss" scoped></style>
