<script setup lang="ts">
import { ref, onMounted } from 'vue'

const props = defineProps<{
  isDark: boolean
  accentColor: 'emerald' | 'indigo' | 'violet' | 'rose' | 'amber'
}>()

const emit = defineEmits<{
  (e: 'search', repo: string): void
}>()

const repoInput = ref('')
const recentRepos = ref<string[]>([])

const accentMap = {
  emerald: { bg: 'bg-emerald-600 hover:bg-emerald-500', text: 'text-emerald-500 dark:text-emerald-400', ring: 'focus:ring-emerald-500' },
  indigo: { bg: 'bg-indigo-600 hover:bg-indigo-500', text: 'text-indigo-500 dark:text-indigo-400', ring: 'focus:ring-indigo-500' },
  violet: { bg: 'bg-violet-600 hover:bg-violet-500', text: 'text-violet-500 dark:text-violet-400', ring: 'focus:ring-violet-500' },
  rose: { bg: 'bg-rose-600 hover:bg-rose-500', text: 'text-rose-500 dark:text-rose-400', ring: 'focus:ring-rose-500' },
  amber: { bg: 'bg-amber-600 hover:bg-amber-500', text: 'text-amber-500 dark:text-amber-400', ring: 'focus:ring-amber-500' },
}

onMounted(() => {
  try {
    const saved = localStorage.getItem('booom_recent_repos')
    if (saved) {
      recentRepos.value = JSON.parse(saved)
    }
  } catch (e) {
    // ignore
  }
})

const saveRecent = (repo: string) => {
  const list = [repo, ...recentRepos.value.filter(r => r !== repo)].slice(0, 5)
  recentRepos.value = list
  try {
    localStorage.setItem('booom_recent_repos', JSON.stringify(list))
  } catch (e) {
    // ignore
  }
}

const handleSubmit = () => {
  const trimmed = repoInput.value.trim()
  if (trimmed) {
    saveRecent(trimmed)
    emit('search', trimmed)
  }
}

const selectRepo = (repo: string) => {
  repoInput.value = repo
  saveRecent(repo)
  emit('search', repo)
}

const clearHistory = () => {
  recentRepos.value = []
  try {
    localStorage.removeItem('booom_recent_repos')
  } catch (e) {
    // ignore
  }
}

const popularRepos = [
  'vuejs/core',
  'facebook/react',
  'tailwindlabs/tailwindcss',
  'torvalds/linux'
]
</script>

<template>
  <div class="w-full max-w-2xl mx-auto space-y-4">
    <div :class="[isDark ? 'bg-slate-900 border-slate-800 text-white' : 'bg-white border-slate-200 text-slate-900 shadow-lg', 'border rounded-2xl p-6 transition-colors']">
      <h2 class="text-2xl font-bold tracking-tight mb-2 text-center">GitHub Repository Inspector</h2>
      <p :class="isDark ? 'text-slate-400' : 'text-slate-600'" class="text-sm mb-6 text-center">
        Enter any public GitHub repository (<span :class="isDark ? 'text-slate-200' : 'text-slate-800'" class="font-medium">owner/repo</span>) to explore its stats and details.
      </p>

      <form @submit.prevent="handleSubmit" class="flex flex-col sm:flex-row gap-3">
        <div class="relative flex-1">
          <div class="absolute inset-y-0 left-0 pl-3.5 flex items-center pointer-events-none text-slate-400 font-mono text-sm">
            github.com/
          </div>
          <input
            v-model="repoInput"
            type="text"
            placeholder="e.g. vuejs/core"
            :class="[
              isDark ? 'bg-slate-950 border-slate-700 text-white placeholder-slate-500' : 'bg-slate-50 border-slate-300 text-slate-900 placeholder-slate-400',
              accentMap[accentColor].ring,
              'w-full pl-28 pr-4 py-3 border rounded-xl focus:outline-none focus:ring-2 focus:border-transparent transition-all font-mono text-sm'
            ]"
          />
        </div>
        <button
          type="submit"
          :class="[accentMap[accentColor].bg, accentMap[accentColor].ring, 'px-6 py-3 text-white font-semibold rounded-xl shadow-lg transition-all focus:outline-none focus:ring-2 focus:ring-offset-2 flex items-center justify-center gap-2']"
        >
          <svg class="w-5 h-5" width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
          </svg>
          Inspect
        </button>
      </form>

      <div class="mt-4 flex flex-wrap items-center justify-center gap-2 text-xs">
        <span :class="isDark ? 'text-slate-400' : 'text-slate-500'" class="font-medium">Popular:</span>
        <button
          v-for="repo in popularRepos"
          :key="repo"
          @click="selectRepo(repo)"
          :class="[isDark ? 'bg-slate-800 hover:bg-slate-700 text-slate-300' : 'bg-slate-100 hover:bg-slate-200 text-slate-700', 'px-2.5 py-1 rounded-lg transition-colors font-mono']"
        >
          {{ repo }}
        </button>
      </div>
    </div>

    <!-- Recent Search History Card -->
    <div v-if="recentRepos.length > 0" :class="[isDark ? 'bg-slate-900/60 border-slate-800/80 text-slate-300' : 'bg-white/80 border-slate-200 text-slate-700 shadow-sm', 'border rounded-2xl p-4 flex items-center justify-between gap-4 transition-colors']">
      <div class="flex items-center gap-2 overflow-x-auto py-1">
        <span class="text-xs font-medium whitespace-nowrap flex items-center gap-1">
          🕒 Recent:
        </span>
        <button
          v-for="repo in recentRepos"
          :key="repo"
          @click="selectRepo(repo)"
          :class="[accentMap[accentColor].text, isDark ? 'bg-slate-800 hover:bg-slate-700' : 'bg-slate-100 hover:bg-slate-200', 'px-2.5 py-1 rounded-lg transition-colors font-mono text-xs whitespace-nowrap']"
        >
          {{ repo }}
        </button>
      </div>
      <button
        @click="clearHistory"
        class="text-xs text-slate-400 hover:text-slate-200 transition-colors whitespace-nowrap px-2 py-1"
        title="Clear history"
      >
        Clear
      </button>
    </div>
  </div>
</template>
