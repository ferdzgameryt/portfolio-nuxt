<template>
  <article
    class="certification-card p-4 text-center
    bg-[#061d31] rounded-lg shadow-3xl shadow-[#1e2948]
    hover:scale-105"
  >
    <img
      :src="image"
      :alt="`${title} Certification`"
      class="rounded-lg cursor-pointer"
      @click="$emit('preview', image)"
    >

    <p class="block font-bold text-white-100 pt-2 m-2 text-2xl">
      Microsoft Office Specialist:
      <br>
      {{ title }}
      <br>
      Associate
    </p>

    <a
      :href="verificationUrl"
      target="_blank"
      rel="noopener noreferrer"
      class="mt-3 px-4 py-2 bg-[#23649d] text-white font-semibold
      rounded-lg hover:bg-[#18354E] transition"
    >
      Verify Certification
    </a>
  </article>
</template>

<script setup lang="ts">
defineProps<{
  title: string
  image: string
  verificationUrl: string
}>()

defineEmits<{
  preview: [image: string]
}>()
</script>
