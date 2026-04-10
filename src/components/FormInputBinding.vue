<template>
  <Card>
    <div>
      <p>Message: {{ message }}</p>
      <input v-model="message" />
    </div>
    <div>
      <p>Number: {{ number }}</p>
      <input v-model.number="number" type="number" />
    </div>

    <div>
      <p>Checked names: {{ checkedNames.join(', ') }}</p>
      <label>
        <input type="checkbox" value="Alya" v-model="checkedNames" />
        Alya
      </label>
      <label>
        <input type="checkbox" value="Joni" v-model="checkedNames" />
        Joni
      </label>
      <label>
        <input type="checkbox" value="Hakim" v-model="checkedNames" />
        Hakim
      </label>
    </div>

    <div>
      <label for="fruit" class="pr-1">Choose a fruit:</label>
      <select id="fruit" v-model="selected">
        <option>Apel</option>
        <option>Jeruk</option>
        <option>Pisang</option>
      </select>
    </div>
  </Card>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import Card from './Card.vue'

const message = ref('Your name')
const number = ref(0)
const checkedNames = ref([])
const selected = ref('')
</script>

<style lang="scss" scoped></style>
