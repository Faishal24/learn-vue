<template>
  <div class="card">
    <slot />
  </div>
</template>

<script setup lang="ts"></script>

<style scoped>
.card {
  padding: 1em;
  border: 1px solid gray;
  border-radius: 0.25em;
  overflow: hidden;
  display: flex;
  gap: 1em;
  align-items: center;
  flex-wrap: wrap;
}
</style>
