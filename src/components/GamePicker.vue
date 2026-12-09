<script setup>
defineProps({
  selectedGame: String,
  gameCount: Number
})

defineEmits(['pick-game'])
</script>

<template>
  <section class="flex h-full min-h-112.5 flex-col items-center justify-center rounded-3xl border border-slate-700 bg-slate-800 p-10 text-center">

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

      <p class="mx-auto mb-8 max-w-sm leading-relaxed text-slate-400">
        Choose a random game from your personal library and
        spend less time deciding.
      </p>
    </div>

    <button
      @click="$emit('pick-game')"
      :disabled="gameCount === 0"
      class="cursor-pointer rounded-xl bg-blue-600 px-6 py-3 font-semibold text-white hover:bg-blue-700 disabled:cursor-not-allowed disabled:opacity-50"
    >
      {{ selectedGame ? 'Reroll' : 'Pick a Game' }}
    </button>

  </section>
</template>
