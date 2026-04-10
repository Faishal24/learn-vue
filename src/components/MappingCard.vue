<template>
  <Card class="items-start! flex-col">
    <div>
      <div v-for="author in authors" :key="author.name">
        <h3>{{ author.name }}</h3>
        <ol>
          <li v-for="{ title, year } in author.books" :key="title" class="list-inside list-decimal">
            {{ title }} ({{ year }})
          </li>
        </ol>
      </div>
    </div>

    <div class="flex">
      <p class="pr-1">Even numbers:</p>
      <div class="flex gap-1">
      <span v-for="num in filteredNumbers" :key="num">{{ num }}</span>
      </div>
    </div>
  </Card>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import Card from './Card.vue'

const authors = [
  {
    name: 'Anindya',
    books: [
      {
        title: 'Political Farm',
        year: 2024,
      },
      {
        title: 'Ocean of Thoughts',
        year: 2023,
      },
      {
        title: 'Starry Night',
        year: 2019,
      },
    ],
  },
  {
    name: 'Satyarth',
    books: [
      {
        title: 'The Last Leaf',
        year: 2022,
      },
    ],
  },
]

const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

const filteredNumbers = computed(() => {
  return numbers.filter((n) => n % 2 === 0)
})
</script>

<style lang="scss" scoped></style>
