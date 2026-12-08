<script setup>
defineProps({
  gameCount: Number
})

defineEmits(['view-library'])
</script>

<template>
  <div class="flex flex-col gap-4">
    <section class="rounded-2xl border border-slate-700 bg-slate-800 p-6">
      <p class="mb-2 text-slate-400">Games in your library</p>

      <h2 class="mb-4 text-4xl font-bold text-white">
        {{ gameCount }}
      </h2>

      <button
        @click="$emit('view-library')"
        class="cursor-pointer font-medium text-sky-400 hover:text-sky-300"
      >
        View Library →
      </button>
    </section>

    <section class="rounded-2xl border border-slate-700 bg-slate-800 p-6">
      <h2 class="mb-2 font-bold text-white">
        💾 Always saved
      </h2>

      <p class="text-sm text-slate-400">
        Your game library stays with you.
      </p>
    </section>
  </div>
</template>
