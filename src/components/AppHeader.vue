<script setup>
defineProps({
  currentPage: String
})

defineEmits(['change-page'])
</script>

<template>
  <header class="border-b border-slate-800 bg-slate-900">
    <div class="mx-auto flex max-w-7xl items-center justify-between px-5 py-4">

      <div class="flex items-center gap-3">
        <div class="rounded-xl bg-blue-600 p-2">
          🎮
        </div>
        <span class="font-bold text-white">Game Picker</span>
      </div>

      <nav class="flex gap-2 rounded-xl border border-slate-700 p-1">
        <button
          @click="$emit('change-page', 'home')"
          :class="currentPage === 'home'
            ? 'bg-blue-950 text-sky-400'
            : 'text-slate-400 hover:bg-slate-800'"
          class="cursor-pointer rounded-lg px-4 py-2"
        >
          Home
        </button>

        <button
          @click="$emit('change-page', 'library')"
          :class="currentPage === 'library'
            ? 'bg-blue-950 text-sky-400'
            : 'text-slate-400 hover:bg-slate-800'"
          class="cursor-pointer rounded-lg px-4 py-2"
        >
          Library
        </button>
      </nav>

    </div>
  </header>
</template>
