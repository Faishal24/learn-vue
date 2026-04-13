<template>
  <p class="pb-2">
    Lorem ipsum dolor sit amet consectetur adipisicing elit. Dolor eum doloremque aperiam vel
    dignissimos! Autem quas minus eius ipsam sequi!
  </p>
  <div class="flex gap-2">
    <button @click="$emit('decrease-text')">Decrease</button>
    <button @click="$emit('enlarge-text')">Increase</button>
  </div>
</template>

<script setup lang="ts">
defineEmits(['decrease-text', 'enlarge-text'])
</script>

<style lang="scss" scoped></style>
