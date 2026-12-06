<script setup lang="ts">
import { ref } from 'vue'

const emit = defineEmits<{
  (e: 'search', repo: string): void
}>()

const repoInput = ref('')

const handleSubmit = () => {
  const trimmed = repoInput.value.trim()
  if (trimmed) {
    emit('search', trimmed)
  }
}

const selectQuickRepo = (repo: string) => {
  repoInput.value = repo
  emit('search', repo)
}

const popularRepos = [
  'vuejs/core',
  'facebook/react',
  'tailwindlabs/tailwindcss',
  'torvalds/linux'
]
</script>

<template>
  <div class="w-full max-w-2xl mx-auto bg-slate-900 border border-slate-800 rounded-2xl p-6 shadow-xl">
    <h2 class="text-2xl font-bold tracking-tight text-white mb-2 text-center">GitHub Repository Inspector</h2>
    <p class="text-slate-400 text-sm mb-6 text-center">
      Enter any public GitHub repository (<span class="text-slate-200 font-medium">owner/repo</span>) to explore its stats and details.
    </p>

    <form @submit.prevent="handleSubmit" class="flex flex-col sm:flex-row gap-3">
      <div class="relative flex-1">
        <div class="absolute inset-y-0 left-0 pl-3.5 flex items-center pointer-events-none text-slate-500 font-mono">
          github.com/
        </div>
        <input
          v-model="repoInput"
          type="text"
          placeholder="e.g. vuejs/core"
          class="w-full pl-28 pr-4 py-3 bg-slate-950 border border-slate-700 rounded-xl text-white placeholder-slate-500 focus:outline-none focus:ring-2 focus:ring-emerald-500 focus:border-transparent transition-all font-mono text-sm"
        />
      </div>
      <button
        type="submit"
        class="px-6 py-3 bg-emerald-600 hover:bg-emerald-500 text-white font-semibold rounded-xl shadow-lg shadow-emerald-900/20 transition-all focus:outline-none focus:ring-2 focus:ring-emerald-400 focus:ring-offset-2 focus:ring-offset-slate-900 flex items-center justify-center gap-2"
      >
        <svg class="w-5 h-5" width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
        </svg>
        Inspect
      </button>
    </form>

    <div class="mt-4 flex flex-wrap items-center justify-center gap-2 text-xs text-slate-400">
      <span class="text-slate-500">Popular:</span>
      <button
        v-for="repo in popularRepos"
        :key="repo"
        @click="selectQuickRepo(repo)"
        class="px-2.5 py-1 bg-slate-800 hover:bg-slate-700 text-slate-300 rounded-lg transition-colors font-mono"
      >
        {{ repo }}
      </button>
    </div>
  </div>
</template>
