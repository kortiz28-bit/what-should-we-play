<script setup>
defineProps({
  selectedGame: String,
  gameCount: Number
})

defineEmits(['pick-game'])
</script>

<template>
  <section class="flex min-h-80 flex-col items-center justify-center rounded-2xl border border-slate-700 bg-slate-800 p-10 text-center">

    <div class="mb-5 rounded-2xl bg-slate-700 p-4 text-3xl">
      ✨
    </div>

    <div v-if="selectedGame">
      <p class="mb-2 text-sm font-bold text-sky-400">
        TONIGHT'S PICK
      </p>

      <h2 class="mb-6 text-3xl font-bold text-white">
        {{ selectedGame }}
      </h2>
    </div>

    <div v-else>
      <h2 class="mb-3 text-2xl font-bold text-white">
        Ready when you are
      </h2>

      <p class="mb-6 text-slate-400">
        Let us randomly choose a game from your library.
      </p>
    </div>

    <button
      @click="$emit('pick-game')"
      :disabled="gameCount === 0"
      class="cursor-pointer rounded-xl bg-blue-600 px-6 py-3 font-medium text-white hover:bg-blue-700 disabled:cursor-not-allowed disabled:opacity-50"
    >
      {{ selectedGame ? 'Reroll' : 'Pick a Game' }}
    </button>

  </section>
</template>
