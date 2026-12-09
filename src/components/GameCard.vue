<script setup>
defineProps({
  game: String
})

defineEmits(['remove-game'])
</script>

<template>
  <div
    class="game-card flex items-center justify-between gap-3 rounded-2xl border border-slate-700 bg-slate-800"
  >
    <div class="flex items-center gap-3">
      <div class="game-accent"></div>

      <span class="text-sm font-semibold text-white">
        {{ game }}
      </span>
    </div>

    <button
      @click="$emit('remove-game')"
      :aria-label="'Remove ' + game"
      class="cursor-pointer rounded-lg border border-slate-700 p-2 text-slate-400 hover:bg-slate-700 hover:text-red-400"
    >
      <svg
        xmlns="http://www.w3.org/2000/svg"
        width="16"
        height="16"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="1.5"
        stroke-linecap="round"
        stroke-linejoin="round"
      >
        <path d="M3 6h18M8 6V3h8v3M5 6l1 15h12l1-15M10 10v7M14 10v7" />
      </svg>
    </button>
  </div>
</template>

<style scoped>
.game-card {
  min-height: 96px;
  padding: 20px;
}

.game-accent {
  width: 4px;
  height: 32px;
  background-color: #38bdf8;
  border-radius: 4px;
  flex-shrink: 0;
}
</style>
