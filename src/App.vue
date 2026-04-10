<script setup lang="ts">
import InterpolationCard from './components/InterpolationCard.vue'
import DisabledButtonCard from './components/DisabledButtonCard.vue'
import ExpressionBinding from './components/ExpressionBinding.vue'
import ConditionalCard from './components/ConditionalCard.vue'
import ReactiveCard from './components/ReactiveCard.vue'
import ClassBindingCard from './components/ClassBindingCard.vue'
import MappingCard from './components/MappingCard.vue'
import EventHandlingCard from './components/EventHandlingCard.vue'
import FormInputBinding from './components/FormInputBinding.vue'
import ComponentBasicCard from './components/ComponentBasicCard.vue'
</script>

<template>
  <div class="wrapper">
    <InterpolationCard />
    <DisabledButtonCard />
    <ExpressionBinding />
    <ConditionalCard />
    <ReactiveCard />
    <ClassBindingCard />
    <MappingCard />
    <EventHandlingCard />
    <FormInputBinding />
    <ComponentBasicCard />
  </div>
</template>

<style scoped>
.wrapper {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 8px;
  padding: 64px;
  /* align-items: start; */
}
</style>
