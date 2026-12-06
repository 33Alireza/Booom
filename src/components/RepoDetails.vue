<script setup lang="ts">
import { ref, computed } from 'vue'

interface RepoOwner {
  login: string
  avatar_url: string
  html_url: string
}

interface License {
  name: string
  spdx_id?: string
  url?: string
}

export interface CommitData {
  sha: string
  html_url: string
  commit: {
    message: string
    author: {
      name: string
      date: string
    }
  }
  author?: {
    login: string
    avatar_url: string
    html_url: string
  } | null
}

export interface ContributorData {
  id: number
  login: string
  avatar_url: string
  html_url: string
  contributions: number
}

export interface ReleaseData {
  id: number
  name: string
  tag_name: string
  published_at: string
  html_url: string
  body: string
}

export interface IssueData {
  id: number
  number: number
  title: string
  html_url: string
  state: string
  created_at: string
  user: {
    login: string
    avatar_url: string
  }
  pull_request?: any
  labels: Array<{ id: number; name: string; color: string }>
}

export interface TreeItem {
  path: string
  mode: string
  type: string
  sha: string
  size?: number
  url: string
}

export interface RepoData {
  id: number
  name: string
  full_name: string
  description: string | null
  html_url: string
  homepage: string | null
  stargazers_count: number
  forks_count: number
  open_issues_count: number
  watchers_count: number
  network_count?: number
  subscribers_count?: number
  language: string | null
  languages_url: string
  owner: RepoOwner
  license: License | null
  created_at: string
  updated_at: string
  default_branch: string
  topics: string[]
}

const props = defineProps<{
  repo: RepoData
  languages: Record<string, number>
  readmeHtml: string
  commits: CommitData[]
  contributors: ContributorData[]
  releases: ReleaseData[]
  issues: IssueData[]
  treeFiles: TreeItem[]
  licenseInfo: any
  isDark: boolean
  accentColor: 'emerald' | 'indigo' | 'violet' | 'rose' | 'amber'
}>()

const emit = defineEmits<{
  (e: 'back'): void
}>()

const activeTab = ref<'overview' | 'readme' | 'commits' | 'contributors' | 'releases' | 'issues' | 'files'>('overview')
const copySuccess = ref(false)
const showLicenseModal = ref(false)
const fileSearch = ref('')

const accentClasses = {
  emerald: { bg: 'bg-emerald-600 hover:bg-emerald-500', text: 'text-emerald-400', border: 'border-emerald-500', badge: 'bg-emerald-950/80 text-emerald-400 border-emerald-800' },
  indigo: { bg: 'bg-indigo-600 hover:bg-indigo-500', text: 'text-indigo-400', border: 'border-indigo-500', badge: 'bg-indigo-950/80 text-indigo-400 border-indigo-800' },
  violet: { bg: 'bg-violet-600 hover:bg-violet-500', text: 'text-violet-400', border: 'border-violet-500', badge: 'bg-violet-950/80 text-violet-400 border-violet-800' },
  rose: { bg: 'bg-rose-600 hover:bg-rose-500', text: 'text-rose-400', border: 'border-rose-500', badge: 'bg-rose-950/80 text-rose-400 border-rose-800' },
  amber: { bg: 'bg-amber-600 hover:bg-amber-500', text: 'text-amber-400', border: 'border-amber-500', badge: 'bg-amber-950/80 text-amber-400 border-amber-800' },
}

const getLangColor = (name: string): string => {
  const colors: Record<string, string> = {
    TypeScript: '#3178c6',
    JavaScript: '#f1e05a',
    Vue: '#41b883',
    HTML: '#e34c26',
    CSS: '#563d7c',
    Python: '#3572A5',
    Java: '#b07219',
    Go: '#00ADD8',
    Rust: '#dea584',
    C: '#555555',
    'C++': '#f34b7d',
    Ruby: '#701516',
    PHP: '#4F5D95',
    Shell: '#89e051',
    Swift: '#ffac45',
    Kotlin: '#A97BFF',
    'C#': '#178600',
    Dart: '#00B4AB',
    Scala: '#c22d40',
    Elixir: '#6e4a7e',
    Haskell: '#5e5086',
  }
  return colors[name] || '#858585'
}

const languageStats = computed(() => {
  const total = Object.values(props.languages).reduce((acc, val) => acc + val, 0)
  if (total === 0) return []

  return Object.entries(props.languages)
    .map(([name, bytes]) => ({
      name,
      percentage: ((bytes / total) * 100).toFixed(1),
      color: getLangColor(name)
    }))
    .sort((a, b) => parseFloat(b.percentage) - parseFloat(a.percentage))
})

const filteredFiles = computed(() => {
  if (!fileSearch.value) return props.treeFiles.slice(0, 100)
  const q = fileSearch.value.toLowerCase()
  return props.treeFiles.filter(f => f.path.toLowerCase().includes(q)).slice(0, 100)
})

const formatDate = (dateString: string) => {
  return new Date(dateString).toLocaleDateString(undefined, {
    year: 'numeric',
    month: 'short',
    day: 'numeric'
  })
}

const processedReadmeHtml = computed(() => {
  if (!props.readmeHtml) return ''
  const ownerRepo = props.repo.full_name
  const branch = props.repo.default_branch || 'main'

  let html = props.readmeHtml

  // Replace relative img src
  html = html.replace(/src="(?!(?:http:\/\/|https:\/\/|\/\/|data:))(.*?)"/g, (match, p1) => {
    const cleanPath = p1.startsWith('./') ? p1.slice(2) : p1
    return `src="https://raw.githubusercontent.com/${ownerRepo}/${branch}/${cleanPath}"`
  })

  // Replace relative a href
  html = html.replace(/href="(?!(?:http:\/\/|https:\/\/|\/\/|#))(.*?)"/g, (match, p1) => {
    return `href="https://github.com/${ownerRepo}/blob/${branch}/${p1}"`
  })

  return html
})

const copyMarkdownSummary = () => {
  const markdown = `### [${props.repo.full_name}](${props.repo.html_url})
> ${props.repo.description || 'No description'}

- ⭐ **Stars:** ${props.repo.stargazers_count.toLocaleString()}
- 🍴 **Forks:** ${props.repo.forks_count.toLocaleString()}
- 🐛 **Open Issues:** ${props.repo.open_issues_count.toLocaleString()}
- 💻 **Primary Language:** ${props.repo.language || 'N/A'}
- ⚖️ **License:** ${props.repo.license?.name || 'None'}
`
  navigator.clipboard.writeText(markdown).then(() => {
    copySuccess.value = true
    setTimeout(() => {
      copySuccess.value = false
    }, 2500)
  })
}
</script>

<template>
  <div class="w-full max-w-5xl mx-auto space-y-6">
    <!-- Top Action Bar -->
    <div class="flex flex-col sm:flex-row items-center justify-between gap-4">
      <button
        @click="emit('back')"
        :class="[isDark ? 'bg-slate-900 hover:bg-slate-800 border-slate-800 text-slate-300' : 'bg-white hover:bg-slate-100 border-slate-300 text-slate-700', 'w-full sm:w-auto inline-flex items-center justify-center gap-2 px-4 py-2 border rounded-xl text-sm font-medium transition-colors shadow-sm']"
      >
        <svg class="w-4 h-4" width="16" height="16" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18" />
        </svg>
        Back to Search
      </button>

      <div class="flex items-center gap-2 w-full sm:w-auto justify-end">
        <button
          @click="copyMarkdownSummary"
          :class="[isDark ? 'bg-slate-800 hover:bg-slate-700 border-slate-700 text-slate-200' : 'bg-white hover:bg-slate-100 border-slate-300 text-slate-800', 'inline-flex items-center gap-2 px-4 py-2 border rounded-xl text-sm font-medium transition-colors shadow-sm']"
        >
          <svg class="w-4 h-4" width="16" height="16" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 5H6a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2v-1M8 5a2 2 0 002 2h2a2 2 0 002-2M8 5a2 2 0 012-2h2a2 2 0 012 2m0 0h2a2 2 0 012 2v3m2 4H10m0 0l3-3m-3 3l3 3" />
          </svg>
          <span>{{ copySuccess ? 'Copied Summary!' : 'Copy Summary' }}</span>
        </button>

        <a
          :href="repo.html_url"
          target="_blank"
          rel="noopener noreferrer"
          :class="[accentClasses[accentColor].bg, 'inline-flex items-center gap-2 px-4 py-2 text-white rounded-xl text-sm font-semibold transition-colors shadow-lg']"
        >
          <span>GitHub</span>
          <svg class="w-4 h-4" width="16" height="16" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
          </svg>
        </a>
      </div>
    </div>

    <!-- Main Card Header -->
    <div :class="[isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200 shadow-md', 'border rounded-2xl p-6 md:p-8 space-y-6 transition-colors']">
      <div class="flex flex-col md:flex-row md:items-center justify-between gap-6">
        <div class="flex items-start gap-4">
          <img
            :src="repo.owner.avatar_url"
            :alt="repo.owner.login"
            class="w-16 h-16 rounded-2xl border border-slate-700 bg-slate-800 flex-shrink-0 shadow"
          />
          <div class="space-y-1">
            <div class="flex items-center gap-2 text-xs md:text-sm" :class="isDark ? 'text-slate-400' : 'text-slate-600'">
              <a :href="repo.owner.html_url" target="_blank" :class="[accentClasses[accentColor].text, 'hover:underline']">
                {{ repo.owner.login }}
              </a>
              <span>/</span>
              <span :class="isDark ? 'text-white font-semibold' : 'text-slate-900 font-semibold'">{{ repo.name }}</span>
            </div>
            <h1 class="text-2xl md:text-3xl font-extrabold tracking-tight" :class="isDark ? 'text-white' : 'text-slate-900'">
              {{ repo.full_name }}
            </h1>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-3">
          <button
            v-if="repo.license"
            @click="showLicenseModal = true"
            :class="[isDark ? 'bg-slate-800 border-slate-700 text-slate-300 hover:border-slate-500' : 'bg-slate-100 border-slate-300 text-slate-700 hover:border-slate-400', 'px-3 py-1.5 border rounded-lg text-xs font-medium transition-colors cursor-pointer flex items-center gap-1.5 shadow-sm']"
            title="Click to view full license details"
          >
            <span>⚖️ {{ repo.license.name }}</span>
            <span class="text-[10px] opacity-70">(View)</span>
          </button>
          <div :class="[isDark ? 'bg-slate-800 border-slate-700' : 'bg-slate-100 border-slate-300 text-slate-800', 'px-3 py-1.5 border rounded-lg text-xs font-mono font-medium']" :style="{ color: isDark ? undefined : '#047857' }">
            🌿 {{ repo.default_branch }}
          </div>
        </div>
      </div>

      <p :class="isDark ? 'text-slate-300' : 'text-slate-600'" class="text-base leading-relaxed">
        {{ repo.description || 'No description provided for this repository.' }}
      </p>

      <!-- Homepage Link if available -->
      <div v-if="repo.homepage" class="flex items-center gap-2 text-sm">
        <span :class="isDark ? 'text-slate-500' : 'text-slate-400'">Website:</span>
        <a
          :href="repo.homepage"
          target="_blank"
          rel="noopener noreferrer"
          :class="[accentClasses[accentColor].text, 'hover:underline truncate max-w-md']"
        >
          {{ repo.homepage }}
        </a>
      </div>

      <!-- Topics / Tags -->
      <div v-if="repo.topics && repo.topics.length > 0" class="flex flex-wrap gap-2 pt-2">
        <span
          v-for="topic in repo.topics"
          :key="topic"
          :class="[isDark ? 'bg-slate-800/80 border-slate-700/60 text-slate-300' : 'bg-slate-100 border-slate-300 text-slate-700', 'px-3 py-1 border rounded-full text-xs font-medium transition-colors']"
        >
          #{{ topic }}
        </span>
      </div>
    </div>

    <!-- Tabs Navigation -->
    <div :class="isDark ? 'border-slate-800' : 'border-slate-200'" class="flex border-b overflow-x-auto">
      <button
        @click="activeTab = 'overview'"
        :class="['px-4 py-3 text-sm font-medium border-b-2 transition-colors whitespace-nowrap flex items-center gap-2', activeTab === 'overview' ? `${accentClasses[accentColor].border} ${accentClasses[accentColor].text}` : 'border-transparent text-slate-400 hover:text-slate-200']"
      >
        📊 Overview
      </button>
      <button
        @click="activeTab = 'readme'"
        :class="['px-4 py-3 text-sm font-medium border-b-2 transition-colors whitespace-nowrap flex items-center gap-2', activeTab === 'readme' ? `${accentClasses[accentColor].border} ${accentClasses[accentColor].text}` : 'border-transparent text-slate-400 hover:text-slate-200']"
      >
        📖 README
      </button>
      <button
        @click="activeTab = 'commits'"
        :class="['px-4 py-3 text-sm font-medium border-b-2 transition-colors whitespace-nowrap flex items-center gap-2', activeTab === 'commits' ? `${accentClasses[accentColor].border} ${accentClasses[accentColor].text}` : 'border-transparent text-slate-400 hover:text-slate-200']"
      >
        🕒 Commits <span class="text-xs px-2 py-0.5 rounded-full bg-slate-800 text-slate-300">{{ commits.length }}</span>
      </button>
      <button
        @click="activeTab = 'contributors'"
        :class="['px-4 py-3 text-sm font-medium border-b-2 transition-colors whitespace-nowrap flex items-center gap-2', activeTab === 'contributors' ? `${accentClasses[accentColor].border} ${accentClasses[accentColor].text}` : 'border-transparent text-slate-400 hover:text-slate-200']"
      >
        👥 Contributors <span class="text-xs px-2 py-0.5 rounded-full bg-slate-800 text-slate-300">{{ contributors.length }}</span>
      </button>
      <button
        @click="activeTab = 'releases'"
        :class="['px-4 py-3 text-sm font-medium border-b-2 transition-colors whitespace-nowrap flex items-center gap-2', activeTab === 'releases' ? `${accentClasses[accentColor].border} ${accentClasses[accentColor].text}` : 'border-transparent text-slate-400 hover:text-slate-200']"
      >
        🏷️ Releases <span class="text-xs px-2 py-0.5 rounded-full bg-slate-800 text-slate-300">{{ releases.length }}</span>
      </button>
      <button
        @click="activeTab = 'issues'"
        :class="['px-4 py-3 text-sm font-medium border-b-2 transition-colors whitespace-nowrap flex items-center gap-2', activeTab === 'issues' ? `${accentClasses[accentColor].border} ${accentClasses[accentColor].text}` : 'border-transparent text-slate-400 hover:text-slate-200']"
      >
        🐛 Issues <span class="text-xs px-2 py-0.5 rounded-full bg-slate-800 text-slate-300">{{ issues.length }}</span>
      </button>
      <button
        @click="activeTab = 'files'"
        :class="['px-4 py-3 text-sm font-medium border-b-2 transition-colors whitespace-nowrap flex items-center gap-2', activeTab === 'files' ? `${accentClasses[accentColor].border} ${accentClasses[accentColor].text}` : 'border-transparent text-slate-400 hover:text-slate-200']"
      >
        📁 Files <span class="text-xs px-2 py-0.5 rounded-full bg-slate-800 text-slate-300">{{ treeFiles.length }}</span>
      </button>
    </div>

    <!-- TAB 1: OVERVIEW -->
    <div v-if="activeTab === 'overview'" class="space-y-6">
      <!-- Stats Grid -->
      <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
        <div :class="[isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200 shadow-sm', 'border rounded-2xl p-5 space-y-1']">
          <div :class="isDark ? 'text-slate-400' : 'text-slate-500'" class="text-xs font-medium uppercase tracking-wider">⭐ Stars</div>
          <div :class="isDark ? 'text-white' : 'text-slate-900'" class="text-2xl md:text-3xl font-bold font-mono">{{ repo.stargazers_count.toLocaleString() }}</div>
        </div>
        <div :class="[isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200 shadow-sm', 'border rounded-2xl p-5 space-y-1']">
          <div :class="isDark ? 'text-slate-400' : 'text-slate-500'" class="text-xs font-medium uppercase tracking-wider">🍴 Forks</div>
          <div :class="isDark ? 'text-white' : 'text-slate-900'" class="text-2xl md:text-3xl font-bold font-mono">{{ repo.forks_count.toLocaleString() }}</div>
        </div>
        <div :class="[isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200 shadow-sm', 'border rounded-2xl p-5 space-y-1']">
          <div :class="isDark ? 'text-slate-400' : 'text-slate-500'" class="text-xs font-medium uppercase tracking-wider">🐛 Open Issues</div>
          <div :class="isDark ? 'text-white' : 'text-slate-900'" class="text-2xl md:text-3xl font-bold font-mono">{{ repo.open_issues_count.toLocaleString() }}</div>
        </div>
        <div :class="[isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200 shadow-sm', 'border rounded-2xl p-5 space-y-1']">
          <div :class="isDark ? 'text-slate-400' : 'text-slate-500'" class="text-xs font-medium uppercase tracking-wider">👀 Watchers</div>
          <div :class="isDark ? 'text-white' : 'text-slate-900'" class="text-2xl md:text-3xl font-bold font-mono">{{ repo.watchers_count.toLocaleString() }}</div>
        </div>
      </div>

      <!-- Extra Insights Grid -->
      <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
        <div :class="[isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200 shadow-sm', 'border rounded-2xl p-4 flex items-center justify-between']">
          <div>
            <div :class="isDark ? 'text-slate-400' : 'text-slate-500'" class="text-xs font-medium">Subscribers</div>
            <div :class="isDark ? 'text-white' : 'text-slate-900'" class="text-lg font-bold font-mono">{{ repo.subscribers_count ?? 'N/A' }}</div>
          </div>
          <span class="text-2xl">🔔</span>
        </div>
        <div :class="[isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200 shadow-sm', 'border rounded-2xl p-4 flex items-center justify-between']">
          <div>
            <div :class="isDark ? 'text-slate-400' : 'text-slate-500'" class="text-xs font-medium">Network (Forks)</div>
            <div :class="isDark ? 'text-white' : 'text-slate-900'" class="text-lg font-bold font-mono">{{ repo.network_count ?? repo.forks_count }}</div>
          </div>
          <span class="text-2xl">🌐</span>
        </div>
        <div :class="[isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200 shadow-sm', 'border rounded-2xl p-4 flex items-center justify-between']">
          <div>
            <div :class="isDark ? 'text-slate-400' : 'text-slate-500'" class="text-xs font-medium">Indexed Files</div>
            <div :class="isDark ? 'text-white' : 'text-slate-900'" class="text-lg font-bold font-mono">{{ treeFiles.length || 'N/A' }}</div>
          </div>
          <span class="text-2xl">📂</span>
        </div>
      </div>

      <!-- Languages Breakdown & Timeline -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div :class="[isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200 shadow-sm', 'md:col-span-2 border rounded-2xl p-6 space-y-4']">
          <h3 :class="isDark ? 'text-white' : 'text-slate-900'" class="text-lg font-semibold">Languages Breakdown</h3>
          <div v-if="languageStats.length > 0" class="space-y-4">
            <div class="h-3 w-full bg-slate-800 rounded-full overflow-hidden flex">
              <div
                v-for="lang in languageStats"
                :key="lang.name"
                :style="{ width: `${lang.percentage}%`, backgroundColor: lang.color }"
                :title="`${lang.name}: ${lang.percentage}%`"
              ></div>
            </div>
            <div class="grid grid-cols-2 sm:grid-cols-3 gap-3 pt-2">
              <div v-for="lang in languageStats" :key="lang.name" class="flex items-center gap-2">
                <span class="w-3 h-3 rounded-full flex-shrink-0" :style="{ backgroundColor: lang.color }"></span>
                <span :class="isDark ? 'text-slate-200' : 'text-slate-800'" class="text-sm font-medium truncate">{{ lang.name }}</span>
                <span class="text-xs text-slate-400 font-mono ml-auto">{{ lang.percentage }}%</span>
              </div>
            </div>
          </div>
          <p v-else class="text-slate-500 text-sm">No language statistics available.</p>
        </div>

        <div :class="[isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200 shadow-sm', 'border rounded-2xl p-6 space-y-4']">
          <h3 :class="isDark ? 'text-white' : 'text-slate-900'" class="text-lg font-semibold">Repository Timeline</h3>
          <div class="space-y-3 text-sm">
            <div :class="isDark ? 'border-slate-800' : 'border-slate-200'" class="flex justify-between items-center py-2 border-b">
              <span class="text-slate-400">Created At</span>
              <span :class="isDark ? 'text-white' : 'text-slate-900'" class="font-mono text-xs">{{ formatDate(repo.created_at) }}</span>
            </div>
            <div :class="isDark ? 'border-slate-800' : 'border-slate-200'" class="flex justify-between items-center py-2 border-b">
              <span class="text-slate-400">Last Updated</span>
              <span :class="isDark ? 'text-white' : 'text-slate-900'" class="font-mono text-xs">{{ formatDate(repo.updated_at) }}</span>
            </div>
            <div class="flex justify-between items-center py-2">
              <span class="text-slate-400">Primary Language</span>
              <span :class="accentClasses[accentColor].text" class="font-mono text-xs font-semibold">{{ repo.language || 'None' }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- TAB 2: README -->
    <div v-else-if="activeTab === 'readme'" :class="[isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200 shadow-sm', 'border rounded-2xl p-6 md:p-8']">
      <div v-if="processedReadmeHtml" :class="isDark ? 'prose prose-invert max-w-none text-slate-200' : 'prose max-w-none text-slate-800'" v-html="processedReadmeHtml"></div>
      <div v-else class="text-center py-12 text-slate-500">
        No README.md found for this repository.
      </div>
    </div>

    <!-- TAB 3: COMMITS -->
    <div v-else-if="activeTab === 'commits'" :class="[isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200 shadow-sm', 'border rounded-2xl p-6 space-y-4']">
      <h3 :class="isDark ? 'text-white' : 'text-slate-900'" class="text-lg font-semibold mb-4">Recent Commits</h3>
      <div v-if="commits.length > 0" class="space-y-3">
        <a
          v-for="c in commits"
          :key="c.sha"
          :href="c.html_url"
          target="_blank"
          :class="[isDark ? 'bg-slate-950/60 hover:bg-slate-950 border-slate-800 hover:border-slate-700' : 'bg-slate-50 hover:bg-slate-100 border-slate-200', 'block p-4 border rounded-xl transition-all space-y-1']"
        >
          <div class="flex items-center justify-between text-xs text-slate-400">
            <span :class="accentClasses[accentColor].text" class="font-mono font-semibold">{{ c.sha.substring(0, 7) }}</span>
            <span>{{ formatDate(c.commit.author.date) }}</span>
          </div>
          <p :class="isDark ? 'text-white' : 'text-slate-900'" class="text-sm font-medium line-clamp-2">{{ c.commit.message }}</p>
          <div class="text-xs text-slate-500 pt-1">By {{ c.commit.author.name }}</div>
        </a>
      </div>
      <div v-else class="text-center py-12 text-slate-500">
        No commit activity available.
      </div>
    </div>

    <!-- TAB 4: CONTRIBUTORS -->
    <div v-else-if="activeTab === 'contributors'" :class="[isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200 shadow-sm', 'border rounded-2xl p-6 space-y-4']">
      <h3 :class="isDark ? 'text-white' : 'text-slate-900'" class="text-lg font-semibold mb-4">Top Contributors</h3>
      <div v-if="contributors.length > 0" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4">
        <a
          v-for="user in contributors"
          :key="user.id"
          :href="user.html_url"
          target="_blank"
          :class="[isDark ? 'bg-slate-950/60 hover:bg-slate-950 border-slate-800 hover:border-slate-700' : 'bg-slate-50 hover:bg-slate-100 border-slate-200', 'flex items-center gap-3 p-3 border rounded-xl transition-all']"
        >
          <img :src="user.avatar_url" :alt="user.login" class="w-12 h-12 rounded-xl border border-slate-700 bg-slate-800 flex-shrink-0" />
          <div class="overflow-hidden">
            <h4 :class="isDark ? 'text-white' : 'text-slate-900'" class="text-sm font-semibold truncate">{{ user.login }}</h4>
            <p :class="accentClasses[accentColor].text" class="text-xs font-mono">{{ user.contributions.toLocaleString() }} contributions</p>
          </div>
        </a>
      </div>
      <div v-else class="text-center py-12 text-slate-500">
        No contributor information available.
      </div>
    </div>

    <!-- TAB 5: RELEASES -->
    <div v-else-if="activeTab === 'releases'" :class="[isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200 shadow-sm', 'border rounded-2xl p-6 space-y-4']">
      <h3 :class="isDark ? 'text-white' : 'text-slate-900'" class="text-lg font-semibold mb-4">Releases & Tags</h3>
      <div v-if="releases.length > 0" class="space-y-4">
        <div
          v-for="rel in releases"
          :key="rel.id"
          :class="[isDark ? 'bg-slate-950/60 border-slate-800' : 'bg-slate-50 border-slate-200', 'p-5 border rounded-xl space-y-2']"
        >
          <div class="flex items-center justify-between">
            <a :href="rel.html_url" target="_blank" :class="[isDark ? 'text-white hover:text-emerald-400' : 'text-slate-900 hover:text-emerald-600', 'text-base font-bold transition-colors']">
              {{ rel.name || rel.tag_name }}
            </a>
            <span :class="accentClasses[accentColor].badge" class="text-xs font-mono px-2.5 py-1 border rounded-lg">
              {{ rel.tag_name }}
            </span>
          </div>
          <div class="text-xs text-slate-400">Published on {{ formatDate(rel.published_at) }}</div>
        </div>
      </div>
      <div v-else class="text-center py-12 text-slate-500">
        No releases published for this repository.
      </div>
    </div>

    <!-- TAB 6: ISSUES & PRS -->
    <div v-else-if="activeTab === 'issues'" :class="[isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200 shadow-sm', 'border rounded-2xl p-6 space-y-4']">
      <h3 :class="isDark ? 'text-white' : 'text-slate-900'" class="text-lg font-semibold mb-4">Open Issues & Pull Requests</h3>
      <div v-if="issues.length > 0" class="space-y-3">
        <a
          v-for="issue in issues"
          :key="issue.id"
          :href="issue.html_url"
          target="_blank"
          :class="[isDark ? 'bg-slate-950/60 hover:bg-slate-950 border-slate-800 hover:border-slate-700' : 'bg-slate-50 hover:bg-slate-100 border-slate-200', 'block p-4 border rounded-xl transition-all space-y-2']"
        >
          <div class="flex items-center justify-between text-xs text-slate-400">
            <span class="font-mono font-medium">#{{ issue.number }}</span>
            <span>{{ formatDate(issue.created_at) }}</span>
          </div>
          <p :class="isDark ? 'text-white font-medium' : 'text-slate-900 font-medium'" class="text-sm line-clamp-2">{{ issue.title }}</p>
          <div class="flex flex-wrap items-center gap-2 pt-1">
            <span
              v-for="lbl in issue.labels"
              :key="lbl.id"
              class="px-2 py-0.5 rounded-md text-[10px] font-mono font-semibold"
              :style="{ backgroundColor: `#${lbl.color}`, color: '#fff' }"
            >
              {{ lbl.name }}
            </span>
          </div>
        </a>
      </div>
      <div v-else class="text-center py-12 text-slate-500">
        No open issues or pull requests found.
      </div>
    </div>

    <!-- TAB 7: FILES (CODE TREE BROWSER) -->
    <div v-else-if="activeTab === 'files'" :class="[isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200 shadow-sm', 'border rounded-2xl p-6 space-y-4']">
      <div class="flex flex-col sm:flex-row items-center justify-between gap-4 mb-4">
        <h3 :class="isDark ? 'text-white' : 'text-slate-900'" class="text-lg font-semibold">Repository File Explorer</h3>
        <input
          v-model="fileSearch"
          type="text"
          placeholder="Filter files..."
          :class="[isDark ? 'bg-slate-950 border-slate-700 text-white' : 'bg-slate-50 border-slate-300 text-slate-900', 'px-3 py-1.5 border rounded-xl text-xs font-mono focus:outline-none focus:ring-2 focus:ring-emerald-500 w-full sm:w-64']"
        />
      </div>

      <div v-if="treeFiles.length > 0" :class="[isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200', 'border rounded-xl p-4 max-h-[500px] overflow-y-auto space-y-1 font-mono text-xs']">
        <div
          v-for="file in filteredFiles"
          :key="file.sha"
          class="flex items-center justify-between py-1.5 px-2 hover:bg-slate-800/40 rounded-lg transition-colors"
        >
          <div class="flex items-center gap-2 truncate">
            <span>{{ file.type === 'tree' ? '📁' : '📄' }}</span>
            <span :class="isDark ? 'text-slate-200' : 'text-slate-800'" class="truncate">{{ file.path }}</span>
          </div>
          <span class="text-slate-500 text-[10px] ml-2 flex-shrink-0">{{ file.type }}</span>
        </div>
      </div>
      <div v-else class="text-center py-12 text-slate-500">
        File tree not available for this repository.
      </div>
    </div>
  </div>

  <!-- LICENSE DETAILS MODAL -->
  <div v-if="showLicenseModal" class="fixed inset-0 z-50 bg-black/70 backdrop-blur-sm flex items-center justify-center p-4">
    <div :class="[isDark ? 'bg-slate-900 border-slate-800 text-slate-100' : 'bg-white border-slate-200 text-slate-900', 'w-full max-w-lg border rounded-2xl p-6 space-y-4 shadow-2xl']">
      <div class="flex items-center justify-between">
        <h3 class="text-xl font-bold">License Information</h3>
        <button @click="showLicenseModal = false" class="text-slate-400 hover:text-white text-lg font-bold">×</button>
      </div>
      <div v-if="licenseInfo" class="space-y-3 text-sm">
        <div class="p-3 bg-slate-800/50 rounded-xl space-y-1">
          <div class="text-xs text-slate-400">License Name</div>
          <div class="font-bold text-base text-emerald-400">{{ licenseInfo.name }}</div>
        </div>
        <div v-if="licenseInfo.spdx_id" class="p-3 bg-slate-800/50 rounded-xl space-y-1">
          <div class="text-xs text-slate-400">SPDX ID</div>
          <div class="font-mono text-xs">{{ licenseInfo.spdx_id }}</div>
        </div>
        <div v-if="licenseInfo.body" class="max-h-60 overflow-y-auto p-3 bg-slate-950 rounded-xl font-mono text-xs text-slate-300 whitespace-pre-wrap">
          {{ licenseInfo.body }}
        </div>
      </div>
      <div v-else class="text-sm text-slate-400">
        {{ repo.license?.name || 'Standard repository license.' }}
      </div>
      <div class="flex justify-end pt-2">
        <button
          @click="showLicenseModal = false"
          class="px-5 py-2 bg-emerald-600 hover:bg-emerald-500 text-white rounded-xl text-sm font-semibold transition-colors"
        >
          Close
        </button>
      </div>
    </div>
  </div>
</template>
