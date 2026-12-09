<script setup>
defineProps({
  gameCount: Number
})

defineEmits(['view-library'])
</script>

<template>
  <div class="flex flex-col gap-5">

    <section class="flex min-h-57.5 flex-col rounded-3xl border border-slate-700 bg-slate-800 p-6">

      <div class="mb-8 flex items-start justify-between">
        <div class="rounded-xl bg-blue-500/10 p-3 text-xl text-sky-400">
          📚
        </div>

        <span class="text-xs text-slate-400">
          LIBRARY
        </span>
      </div>

      <h2 class="text-4xl font-bold text-white">
        {{ gameCount }}
      </h2>

      <p class="mb-6 text-sm text-slate-400">
        games ready to play
      </p>

      <button
        @click="$emit('view-library')"
        class="mt-auto cursor-pointer self-start font-semibold text-sky-400 hover:text-sky-300"
      >
        View library →
      </button>

    </section>

    <section class="flex min-h-50 flex-col rounded-3xl border border-slate-700 bg-slate-800 p-6">

      <div class="mb-8 flex items-start justify-between">
        <div class="rounded-xl bg-sky-500/10 p-3 text-xl">
          🎮
        </div>

        <span class="h-2 w-2 rounded-full bg-sky-400"></span>
      </div>

      <h2 class="mb-2 font-bold text-white">
        Always saved
      </h2>

      <p class="text-sm leading-relaxed text-slate-400">
        Your library stays on this device,
        even after you refresh.
      </p>

    </section>

  </div>
</template>
