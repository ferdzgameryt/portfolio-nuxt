<template>
  <article class="tech-card">
    <img :src="image" :alt="name">
    <p>{{ name }}</p>
  </article>
</template>

<script setup lang="ts">
defineProps<{
  name: string
  image: string
}>()
</script>
