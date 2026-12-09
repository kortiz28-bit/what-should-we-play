<script setup>
import { ref } from "vue";
import AppHeader from "./components/AppHeader.vue";
import GamePicker from "./components/GamePicker.vue";
import LibrarySummary from "./components/LibrarySummary.vue";

const currentPage = ref("home");
const games = ref(["Fortnite", "Minecraft", "Roblox", "Deadlock"]);
const newGame = ref("");
const selectedGame = ref("");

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

    <main class="mx-auto max-w-6xl px-5 py-10">
      <section v-if="currentPage === 'home'">
        <p class="mb-2 font-medium text-sky-400">Your dashboard</p>

        <h1 class="mb-3 text-4xl font-bold text-white">What Should We Play?</h1>

        <p class="mb-8 text-slate-400">
          Welcome back. Let your library make the decision for you.
        </p>

        <div class="grid gap-6 md:grid-cols-3">
          <div class="md:col-span-2">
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
        <p class="mb-2 font-medium text-sky-400">Your collection</p>

        <h1 class="mb-3 text-4xl font-bold text-white">Game Library</h1>

        <p class="mb-8 text-slate-400">
          {{ games.length }} games in your rotation.
        </p>

        <form
          @submit.prevent="addGame"
          class="my-8 flex flex-col gap-3 sm:flex-row"
        >
          <input
            v-model="newGame"
            type="text"
            placeholder="Enter game name"
            class="min-w-0 flex-1 rounded-lg border border-slate-700 bg-slate-800 px-4 py-3 text-white placeholder:text-slate-400"
          />

          <button
            type="submit"
            class="cursor-pointer rounded-lg bg-blue-600 px-6 py-3 font-medium text-white hover:bg-blue-700"
          >
            Add Game
          </button>
        </form>

        <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">
          <div
            v-for="(game, index) in games"
            :key="index"
            class="flex items-center justify-between gap-3 rounded-lg bg-blue-50 p-3 text-left"
          >
            <span>{{ game }}</span>

            <button
              @click="removeGame(index)"
              class="cursor-pointer rounded-lg bg-rose-400 px-4 py-2 text-white hover:bg-rose-500"
            >
              Remove
            </button>
          </div>
        </div>

        <p v-if="games.length === 0" class="mt-5">Your library is empty.</p>
      </section>
    </main>
  </div>
</template>
