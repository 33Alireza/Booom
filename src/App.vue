<script setup lang="ts">
import { ref } from 'vue'
import RepoSearch from './components/RepoSearch.vue'
import RepoDetails, { type RepoData, type CommitData, type ContributorData, type ReleaseData, type IssueData, type TreeItem } from './components/RepoDetails.vue'

const repo = ref<RepoData | null>(null)
const languages = ref<Record<string, number>>({})
const readmeHtml = ref<string>('')
const commits = ref<CommitData[]>([])
const contributors = ref<ContributorData[]>([])
const releases = ref<ReleaseData[]>([])
const issues = ref<IssueData[]>([])
const treeFiles = ref<TreeItem[]>([])
const licenseInfo = ref<any>(null)

const loading = ref(false)
const error = ref<string | null>(null)

// Theme & Accent customization
const isDark = ref(true)
const accentColor = ref<'emerald' | 'indigo' | 'violet' | 'rose' | 'amber'>('emerald')

const accentClasses = {
  emerald: { bg: 'bg-emerald-600', text: 'text-emerald-400', ring: 'focus:ring-emerald-500', selection: 'selection:bg-emerald-500' },
  indigo: { bg: 'bg-indigo-600', text: 'text-indigo-400', ring: 'focus:ring-indigo-500', selection: 'selection:bg-indigo-500' },
  violet: { bg: 'bg-violet-600', text: 'text-violet-400', ring: 'focus:ring-violet-500', selection: 'selection:bg-violet-500' },
  rose: { bg: 'bg-rose-600', text: 'text-rose-400', ring: 'focus:ring-rose-500', selection: 'selection:bg-rose-500' },
  amber: { bg: 'bg-amber-600', text: 'text-amber-400', ring: 'focus:ring-amber-500', selection: 'selection:bg-amber-500' },
}

const handleSearch = async (repoFullName: string) => {
  loading.value = true
  error.value = null
  repo.value = null
  languages.value = {}
  readmeHtml.value = ''
  commits.value = []
  contributors.value = []
  releases.value = []
  issues.value = []
  treeFiles.value = []
  licenseInfo.value = null

  try {
    // 1. Fetch Repository Details
    const repoRes = await fetch(`https://api.github.com/repos/${repoFullName}`)
    if (!repoRes.ok) {
      if (repoRes.status === 404) {
        throw new Error(`Repository "${repoFullName}" not found. Please check the spelling (owner/repo).`)
      } else if (repoRes.status === 403) {
        throw new Error(`GitHub API rate limit exceeded. Please try again later or check your network.`)
      } else {
        throw new Error(`Failed to fetch repository (Error ${repoRes.status})`)
      }
    }
    const repoData: RepoData = await repoRes.json()
    repo.value = repoData

    // 2. Fetch Languages, README, Commits, Contributors, Releases, Issues, License in parallel
    const [langRes, readmeRes, commitsRes, contributorsRes, releasesRes, issuesRes, licenseRes, treeRes] = await Promise.all([
      repoData.languages_url ? fetch(repoData.languages_url) : Promise.resolve(null),
      fetch(`https://api.github.com/repos/${repoFullName}/readme`, { headers: { Accept: 'application/vnd.github.html' } }),
      fetch(`https://api.github.com/repos/${repoFullName}/commits?per_page=15`),
      fetch(`https://api.github.com/repos/${repoFullName}/contributors?per_page=15`),
      fetch(`https://api.github.com/repos/${repoFullName}/releases?per_page=10`),
      fetch(`https://api.github.com/repos/${repoFullName}/issues?state=open&per_page=15`),
      fetch(`https://api.github.com/repos/${repoFullName}/license`),
      fetch(`https://api.github.com/repos/${repoFullName}/git/trees/${repoData.default_branch || 'main'}?recursive=1`).catch(() => null)
    ])

    if (langRes && langRes.ok) {
      languages.value = await langRes.json()
    }
    if (readmeRes.ok) {
      readmeHtml.value = await readmeRes.text()
    }
    if (commitsRes.ok) {
      commits.value = await commitsRes.json()
    }
    if (contributorsRes.ok) {
      contributors.value = await contributorsRes.json()
    }
    if (releasesRes.ok) {
      releases.value = await releasesRes.json()
    }
    if (issuesRes.ok) {
      issues.value = await issuesRes.json()
    }
    if (licenseRes.ok) {
      licenseInfo.value = await licenseRes.json()
    }
    if (treeRes && treeRes.ok) {
      const treeData = await treeRes.json()
      treeFiles.value = treeData.tree || []
    }
  } catch (err: any) {
    error.value = err.message || 'An unexpected error occurred while fetching repository details.'
  } finally {
    loading.value = false
  }
}

const handleBack = () => {
  repo.value = null
  error.value = null
}
</script>

<template>
  <div :class="[isDark ? 'bg-slate-950 text-slate-100' : 'bg-slate-100 text-slate-900', 'min-h-screen flex flex-col transition-colors duration-300']">
    <!-- Header -->
    <header :class="[isDark ? 'border-slate-800 bg-slate-950/80' : 'border-slate-200 bg-white/80', 'border-b backdrop-blur sticky top-0 z-50']">
      <div class="max-w-6xl mx-auto px-4 h-16 flex items-center justify-between">
        <div class="flex items-center gap-3 cursor-pointer" @click="handleBack">
          <div :class="[accentClasses[accentColor].bg, 'w-10 h-10 rounded-xl flex items-center justify-center text-white font-bold shadow-lg']">
            <svg class="w-6 h-6" width="24" height="24" fill="currentColor" viewBox="0 0 24 24">
              <path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z" />
            </svg>
          </div>
          <div>
            <span class="font-bold text-lg tracking-tight">Booom</span>
            <span :class="[accentClasses[accentColor].text, 'text-xs block font-mono font-medium']">GitHub Inspector</span>
          </div>
        </div>

        <!-- Theme & Accent Controls -->
        <div class="flex items-center gap-3">
          <!-- Accent color pickers -->
          <div class="hidden sm:flex items-center gap-1.5 bg-slate-900/40 p-1 rounded-xl border border-slate-800">
            <button
              v-for="color in ['emerald', 'indigo', 'violet', 'rose', 'amber'] as const"
              :key="color"
              @click="accentColor = color"
              :class="[
                color === 'emerald' ? 'bg-emerald-500' : '',
                color === 'indigo' ? 'bg-indigo-500' : '',
                color === 'violet' ? 'bg-violet-500' : '',
                color === 'rose' ? 'bg-rose-500' : '',
                color === 'amber' ? 'bg-amber-500' : '',
                accentColor === color ? 'ring-2 ring-white scale-110' : 'opacity-60 hover:opacity-100',
                'w-4 h-4 rounded-full transition-all'
              ]"
              :title="color"
            ></button>
          </div>

          <!-- Dark/Light toggle -->
          <button
            @click="isDark = !isDark"
            :class="[isDark ? 'bg-slate-900 text-amber-400 border-slate-800' : 'bg-slate-200 text-slate-700 border-slate-300', 'p-2 rounded-xl border text-sm transition-colors flex items-center justify-center']"
            :title="isDark ? 'Switch to Light Mode' : 'Switch to Dark Mode'"
          >
            <span v-if="isDark">☀️</span>
            <span v-else>🌙</span>
          </button>
        </div>
      </div>
    </header>

    <!-- Main Body Content -->
    <main class="flex-1 max-w-6xl w-full mx-auto px-4 py-10 flex flex-col items-center justify-center">
      <!-- Loading State -->
      <div v-if="loading" class="flex flex-col items-center justify-center space-y-4 py-20">
        <div :class="[accentClasses[accentColor].text, 'w-12 h-12 border-4 border-current border-t-transparent rounded-full animate-spin']"></div>
        <p :class="isDark ? 'text-slate-400' : 'text-slate-600'" class="text-sm font-medium animate-pulse">Fetching repository details from GitHub...</p>
      </div>

      <!-- Error State -->
      <div v-else-if="error" class="w-full max-w-lg bg-red-950/40 border border-red-800/60 rounded-2xl p-6 text-center space-y-4 shadow-xl">
        <div class="w-12 h-12 rounded-full bg-red-900/50 text-red-400 flex items-center justify-center mx-auto text-xl font-bold">
          !
        </div>
        <div class="space-y-1">
          <h3 class="text-lg font-semibold text-white">Unable to fetch repository</h3>
          <p class="text-red-300 text-sm">{{ error }}</p>
        </div>
        <button
          @click="error = null"
          class="px-5 py-2.5 bg-slate-800 hover:bg-slate-700 text-white rounded-xl text-sm font-medium transition-colors"
        >
          Try Again
        </button>
      </div>

      <!-- Details View -->
      <RepoDetails
        v-else-if="repo"
        :repo="repo"
        :languages="languages"
        :readmeHtml="readmeHtml"
        :commits="commits"
        :contributors="contributors"
        :releases="releases"
        :issues="issues"
        :treeFiles="treeFiles"
        :licenseInfo="licenseInfo"
        :isDark="isDark"
        :accentColor="accentColor"
        @back="handleBack"
      />

      <!-- Search View -->
      <RepoSearch
        v-else
        :isDark="isDark"
        :accentColor="accentColor"
        @search="handleSearch"
      />
    </main>

    <!-- Footer -->
    <footer :class="[isDark ? 'border-slate-900 text-slate-500' : 'border-slate-200 text-slate-400', 'border-t py-6 text-center text-xs']">
      <p>Built with Vue 3, Composition Script Setup, and Tailwind CSS.</p>
    </footer>
  </div>
</template>
