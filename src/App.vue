<script setup>
import { ref, watch } from "vue";
import AppHeader from "./components/AppHeader.vue";
import GamePicker from "./components/GamePicker.vue";
import LibrarySummary from "./components/LibrarySummary.vue";
import GameCard from "./components/GameCard.vue";

const currentPage = ref("home");
const games = ref(
  JSON.parse(localStorage.getItem("games")) ?? [
    "Fortnite",
    "Minecraft",
    "Roblox",
    "Deadlock",
  ],
);
const newGame = ref("");
const showAddForm = ref(false);
const selectedGame = ref("");

watch(
  games,
  (updatedGames) => {
    localStorage.setItem("games", JSON.stringify(updatedGames));
  },
  { deep: true },
);

function pickGame() {
  if (games.value.length === 0) return;

  const randomIndex = Math.floor(Math.random() * games.value.length);
  selectedGame.value = games.value[randomIndex];
}

function addGame() {
  const name = newGame.value.trim();

  if (name !== "") {
    games.value.push(name);
    newGame.value = "";
  }
}

function removeGame(index) {
  games.value.splice(index, 1);
  selectedGame.value = "";
}
</script>

<template>
  <div class="min-h-screen bg-slate-900 text-slate-50">
    <AppHeader
      :current-page="currentPage"
      @change-page="currentPage = $event"
    />

    <main class="mx-auto max-w-7xl px-5 py-14">
      <section v-if="currentPage === 'home'">
        <p class="mb-2 font-medium text-sky-400">Your dashboard</p>

        <h1 class="mb-3 text-5xl font-bold tracking-tight text-white">
          What Should We Play?
        </h1>

        <p class="mb-8 text-slate-400">
          Welcome back. Let your library make the decision for you.
        </p>

        <div class="grid gap-5 md:grid-cols-4">
          <div class="md:col-span-3">
            <GamePicker
              :selected-game="selectedGame"
              :game-count="games.length"
              @pick-game="pickGame"
            />
          </div>

          <LibrarySummary
            :game-count="games.length"
            @view-library="currentPage = 'library'"
          />
        </div>
      </section>

      <section v-else-if="currentPage === 'library'">
        <button
          @click="showAddForm = !showAddForm"
          class="float-right mt-14 cursor-pointer rounded-xl bg-blue-600 px-6 py-3 font-semibold text-white hover:bg-blue-700"
        >
          {{ showAddForm ? "× Close" : "+ Add Game" }}
        </button>
        <p class="mb-2 font-medium text-sky-400">Your collection</p>

        <h1 class="mb-3 text-4xl font-bold text-white">Game Library</h1>

        <p class="mb-8 text-slate-400">
          {{ games.length }} games in your rotation.
        </p>

        <form
          v-if="showAddForm"
          @submit.prevent="addGame"
          class="mb-8 rounded-2xl border border-slate-700 bg-slate-800 p-6"
        >
          <div class="mb-6 flex items-center justify-between">
            <div>
              <h2 class="text-lg font-bold text-white">Add a new game</h2>
              <p class="mt-1 text-sm text-slate-400">
                Enter a title to add it to your library.
              </p>
            </div>

            <button
              type="button"
              @click="showAddForm = false"
              aria-label="Close add game form"
              class="cursor-pointer text-slate-400 hover:text-white"
            >
              ×
            </button>
          </div>

          <label
            for="game-title"
            class="mb-2 block text-xs font-semibold tracking-wider text-slate-400"
          >
            GAME TITLE
          </label>

          <div class="flex flex-col gap-3 sm:flex-row">
            <input
              id="game-title"
              v-model="newGame"
              type="text"
              placeholder="e.g. Hollow Knight"
              class="min-w-0 flex-1 rounded-xl border border-slate-700 bg-slate-900 px-4 py-3 text-white outline-none focus:border-sky-400"
            />

            <button
              type="submit"
              class="cursor-pointer rounded-xl bg-blue-600 px-8 py-3 font-semibold text-white hover:bg-blue-700"
            >
              Add Game
            </button>
          </div>
        </form>

        <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">
          <GameCard
            v-for="(game, index) in games"
            :key="index"
            :game="game"
            @remove-game="removeGame(index)"
          />
        </div>

        <p v-if="games.length === 0" class="mt-5">Your library is empty.</p>
      </section>
    </main>
  </div>
</template>
