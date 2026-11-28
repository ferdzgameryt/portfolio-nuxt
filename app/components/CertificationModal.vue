<template>
  <div
    v-if="open"
    class="fixed inset-0 bg-black/80 flex items-center justify-center z-50"
    role="dialog"
    aria-modal="true"
    aria-label="Certification preview"
    @click="$emit('close')"
  >
    <button
      type="button"
      class="absolute top-5 right-5 text-white text-3xl"
      aria-label="Close certification preview"
      @click="$emit('close')"
    >
      &times;
    </button>

    <img
      :src="image"
      alt="Certification Preview"
      class="max-w-[90%] max-h-[90%] rounded shadow-lg"
      @click.stop
    >
  </div>
</template>

<script setup lang="ts">
defineProps<{
  open: boolean
  image: string
}>()

defineEmits<{
  close: []
}>()
</script>
