<script setup lang="ts">
import { ref, computed } from 'vue'

interface RepoOwner {
  login: string
  avatar_url: string
  html_url: string
}

interface License {
  name: string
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
}>()

const emit = defineEmits<{
  (e: 'back'): void
}>()

const activeTab = ref<'overview' | 'readme' | 'commits' | 'contributors' | 'releases'>('overview')
const copySuccess = ref(false)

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
  <div class="w-full max-w-4xl mx-auto space-y-6">
    <!-- Top Action Bar -->
    <div class="flex flex-col sm:flex-row items-center justify-between gap-4">
      <button
        @click="emit('back')"
        class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-4 py-2 bg-slate-900 hover:bg-slate-800 border border-slate-800 rounded-xl text-slate-300 text-sm font-medium transition-colors"
      >
        <svg class="w-4 h-4" width="16" height="16" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18" />
        </svg>
        Back to Search
      </button>

      <div class="flex items-center gap-2 w-full sm:w-auto justify-end">
        <button
          @click="copyMarkdownSummary"
          class="inline-flex items-center gap-2 px-4 py-2 bg-slate-800 hover:bg-slate-700 text-slate-200 rounded-xl text-sm font-medium transition-colors border border-slate-700"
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
          class="inline-flex items-center gap-2 px-4 py-2 bg-emerald-600 hover:bg-emerald-500 text-white rounded-xl text-sm font-semibold transition-colors shadow-lg shadow-emerald-900/25"
        >
          <span>GitHub</span>
          <svg class="w-4 h-4" width="16" height="16" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
          </svg>
        </a>
      </div>
    </div>

    <!-- Main Card Header -->
    <div class="bg-slate-900 border border-slate-800 rounded-2xl p-6 md:p-8 shadow-xl space-y-6">
      <div class="flex flex-col md:flex-row md:items-center justify-between gap-6">
        <div class="flex items-start gap-4">
          <img
            :src="repo.owner.avatar_url"
            :alt="repo.owner.login"
            class="w-16 h-16 rounded-2xl border border-slate-700 bg-slate-800 flex-shrink-0"
          />
          <div class="space-y-1">
            <div class="flex items-center gap-2 text-slate-400 text-sm">
              <a :href="repo.owner.html_url" target="_blank" class="hover:text-emerald-400 transition-colors">
                {{ repo.owner.login }}
              </a>
              <span>/</span>
              <span class="text-white font-semibold">{{ repo.name }}</span>
            </div>
            <h1 class="text-2xl md:text-3xl font-extrabold text-white tracking-tight">
              {{ repo.full_name }}
            </h1>
          </div>
        </div>

        <div class="flex items-center gap-3">
          <div v-if="repo.license" class="px-3 py-1.5 bg-slate-800 border border-slate-700 rounded-lg text-xs font-medium text-slate-300">
            ⚖️ {{ repo.license.name }}
          </div>
          <div class="px-3 py-1.5 bg-slate-800 border border-slate-700 rounded-lg text-xs font-mono font-medium text-emerald-400">
            🌿 {{ repo.default_branch }}
          </div>
        </div>
      </div>

      <p class="text-slate-300 text-base leading-relaxed">
        {{ repo.description || 'No description provided for this repository.' }}
      </p>

      <!-- Homepage Link if available -->
      <div v-if="repo.homepage" class="flex items-center gap-2 text-sm">
        <span class="text-slate-500">Website:</span>
        <a
          :href="repo.homepage"
          target="_blank"
          rel="noopener noreferrer"
          class="text-emerald-400 hover:underline truncate max-w-md"
        >
          {{ repo.homepage }}
        </a>
      </div>

      <!-- Topics / Tags -->
      <div v-if="repo.topics && repo.topics.length > 0" class="flex flex-wrap gap-2 pt-2">
        <span
          v-for="topic in repo.topics"
          :key="topic"
          class="px-3 py-1 bg-slate-800/80 border border-slate-700/60 rounded-full text-xs font-medium text-slate-300 hover:border-emerald-500/50 transition-colors"
        >
          #{{ topic }}
        </span>
      </div>
    </div>

    <!-- Tabs Navigation -->
    <div class="flex border-b border-slate-800 overflow-x-auto">
      <button
        @click="activeTab = 'overview'"
        :class="['px-5 py-3 text-sm font-medium border-b-2 transition-colors whitespace-nowrap flex items-center gap-2', activeTab === 'overview' ? 'border-emerald-500 text-emerald-400' : 'border-transparent text-slate-400 hover:text-slate-200']"
      >
        📊 Overview
      </button>
      <button
        @click="activeTab = 'readme'"
        :class="['px-5 py-3 text-sm font-medium border-b-2 transition-colors whitespace-nowrap flex items-center gap-2', activeTab === 'readme' ? 'border-emerald-500 text-emerald-400' : 'border-transparent text-slate-400 hover:text-slate-200']"
      >
        📖 README
      </button>
      <button
        @click="activeTab = 'commits'"
        :class="['px-5 py-3 text-sm font-medium border-b-2 transition-colors whitespace-nowrap flex items-center gap-2', activeTab === 'commits' ? 'border-emerald-500 text-emerald-400' : 'border-transparent text-slate-400 hover:text-slate-200']"
      >
        🕒 Commits <span class="text-xs px-2 py-0.5 rounded-full bg-slate-800 text-slate-300">{{ commits.length }}</span>
      </button>
      <button
        @click="activeTab = 'contributors'"
        :class="['px-5 py-3 text-sm font-medium border-b-2 transition-colors whitespace-nowrap flex items-center gap-2', activeTab === 'contributors' ? 'border-emerald-500 text-emerald-400' : 'border-transparent text-slate-400 hover:text-slate-200']"
      >
        👥 Contributors <span class="text-xs px-2 py-0.5 rounded-full bg-slate-800 text-slate-300">{{ contributors.length }}</span>
      </button>
      <button
        @click="activeTab = 'releases'"
        :class="['px-5 py-3 text-sm font-medium border-b-2 transition-colors whitespace-nowrap flex items-center gap-2', activeTab === 'releases' ? 'border-emerald-500 text-emerald-400' : 'border-transparent text-slate-400 hover:text-slate-200']"
      >
        🏷️ Releases <span class="text-xs px-2 py-0.5 rounded-full bg-slate-800 text-slate-300">{{ releases.length }}</span>
      </button>
    </div>

    <!-- TAB 1: OVERVIEW -->
    <div v-if="activeTab === 'overview'" class="space-y-6">
      <!-- Stats Grid -->
      <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
        <div class="bg-slate-900 border border-slate-800 rounded-2xl p-5 shadow-lg space-y-1">
          <div class="text-slate-400 text-xs font-medium uppercase tracking-wider">⭐ Stars</div>
          <div class="text-2xl md:text-3xl font-bold text-white font-mono">{{ repo.stargazers_count.toLocaleString() }}</div>
        </div>
        <div class="bg-slate-900 border border-slate-800 rounded-2xl p-5 shadow-lg space-y-1">
          <div class="text-slate-400 text-xs font-medium uppercase tracking-wider">🍴 Forks</div>
          <div class="text-2xl md:text-3xl font-bold text-white font-mono">{{ repo.forks_count.toLocaleString() }}</div>
        </div>
        <div class="bg-slate-900 border border-slate-800 rounded-2xl p-5 shadow-lg space-y-1">
          <div class="text-slate-400 text-xs font-medium uppercase tracking-wider">🐛 Open Issues</div>
          <div class="text-2xl md:text-3xl font-bold text-white font-mono">{{ repo.open_issues_count.toLocaleString() }}</div>
        </div>
        <div class="bg-slate-900 border border-slate-800 rounded-2xl p-5 shadow-lg space-y-1">
          <div class="text-slate-400 text-xs font-medium uppercase tracking-wider">👀 Watchers</div>
          <div class="text-2xl md:text-3xl font-bold text-white font-mono">{{ repo.watchers_count.toLocaleString() }}</div>
        </div>
      </div>

      <!-- Languages Breakdown & Timeline -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div class="md:col-span-2 bg-slate-900 border border-slate-800 rounded-2xl p-6 shadow-xl space-y-4">
          <h3 class="text-lg font-semibold text-white">Languages Breakdown</h3>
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
                <span class="text-sm font-medium text-slate-200 truncate">{{ lang.name }}</span>
                <span class="text-xs text-slate-400 font-mono ml-auto">{{ lang.percentage }}%</span>
              </div>
            </div>
          </div>
          <p v-else class="text-slate-500 text-sm">No language statistics available.</p>
        </div>

        <div class="bg-slate-900 border border-slate-800 rounded-2xl p-6 shadow-xl space-y-4">
          <h3 class="text-lg font-semibold text-white">Repository Timeline</h3>
          <div class="space-y-3 text-sm">
            <div class="flex justify-between items-center py-2 border-b border-slate-800">
              <span class="text-slate-400">Created At</span>
              <span class="text-white font-mono text-xs">{{ formatDate(repo.created_at) }}</span>
            </div>
            <div class="flex justify-between items-center py-2 border-b border-slate-800">
              <span class="text-slate-400">Last Updated</span>
              <span class="text-white font-mono text-xs">{{ formatDate(repo.updated_at) }}</span>
            </div>
            <div class="flex justify-between items-center py-2">
              <span class="text-slate-400">Primary Language</span>
              <span class="text-emerald-400 font-mono text-xs">{{ repo.language || 'None' }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- TAB 2: README -->
    <div v-else-if="activeTab === 'readme'" class="bg-slate-900 border border-slate-800 rounded-2xl p-6 md:p-8 shadow-xl">
      <div v-if="processedReadmeHtml" class="prose prose-invert max-w-none text-slate-200" v-html="processedReadmeHtml"></div>
      <div v-else class="text-center py-12 text-slate-500">
        No README.md found for this repository.
      </div>
    </div>

    <!-- TAB 3: COMMITS -->
    <div v-else-if="activeTab === 'commits'" class="bg-slate-900 border border-slate-800 rounded-2xl p-6 shadow-xl space-y-4">
      <h3 class="text-lg font-semibold text-white mb-4">Recent Commits (Last 10)</h3>
      <div v-if="commits.length > 0" class="space-y-3">
        <a
          v-for="c in commits"
          :key="c.sha"
          :href="c.html_url"
          target="_blank"
          class="block p-4 bg-slate-950/60 hover:bg-slate-950 border border-slate-800 hover:border-slate-700 rounded-xl transition-all space-y-1"
        >
          <div class="flex items-center justify-between text-xs text-slate-400">
            <span class="font-mono text-emerald-400">{{ c.sha.substring(0, 7) }}</span>
            <span>{{ formatDate(c.commit.author.date) }}</span>
          </div>
          <p class="text-sm font-medium text-white line-clamp-2">{{ c.commit.message }}</p>
          <div class="text-xs text-slate-500 pt-1">By {{ c.commit.author.name }}</div>
        </a>
      </div>
      <div v-else class="text-center py-12 text-slate-500">
        No commit activity available.
      </div>
    </div>

    <!-- TAB 4: CONTRIBUTORS -->
    <div v-else-if="activeTab === 'contributors'" class="bg-slate-900 border border-slate-800 rounded-2xl p-6 shadow-xl space-y-4">
      <h3 class="text-lg font-semibold text-white mb-4">Top Contributors</h3>
      <div v-if="contributors.length > 0" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4">
        <a
          v-for="user in contributors"
          :key="user.id"
          :href="user.html_url"
          target="_blank"
          class="flex items-center gap-3 p-3 bg-slate-950/60 hover:bg-slate-950 border border-slate-800 hover:border-slate-700 rounded-xl transition-all"
        >
          <img :src="user.avatar_url" :alt="user.login" class="w-12 h-12 rounded-xl border border-slate-700 bg-slate-800 flex-shrink-0" />
          <div class="overflow-hidden">
            <h4 class="text-sm font-semibold text-white truncate">{{ user.login }}</h4>
            <p class="text-xs text-emerald-400 font-mono">{{ user.contributions.toLocaleString() }} contributions</p>
          </div>
        </a>
      </div>
      <div v-else class="text-center py-12 text-slate-500">
        No contributor information available.
      </div>
    </div>

    <!-- TAB 5: RELEASES -->
    <div v-else-if="activeTab === 'releases'" class="bg-slate-900 border border-slate-800 rounded-2xl p-6 shadow-xl space-y-4">
      <h3 class="text-lg font-semibold text-white mb-4">Releases & Tags</h3>
      <div v-if="releases.length > 0" class="space-y-4">
        <div
          v-for="rel in releases"
          :key="rel.id"
          class="p-5 bg-slate-950/60 border border-slate-800 rounded-xl space-y-2"
        >
          <div class="flex items-center justify-between">
            <a :href="rel.html_url" target="_blank" class="text-base font-bold text-white hover:text-emerald-400 transition-colors">
              {{ rel.name || rel.tag_name }}
            </a>
            <span class="text-xs font-mono px-2.5 py-1 bg-emerald-950/80 text-emerald-400 border border-emerald-800 rounded-lg">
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
  </div>
</template>
