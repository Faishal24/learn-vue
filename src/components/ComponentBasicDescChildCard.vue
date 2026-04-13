<template>
  <p class="pb-2">
    {{ desc }}
  </p>
</template>

<script setup lang="ts">
defineProps<{
  desc: string
}>()
</script>

<style lang="scss" scoped></style>
