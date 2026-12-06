# Booom - GitHub Repository Inspector 🚀

> **🤖 Built Entirely by AI:** This project was architected, engineered, designed, and implemented from scratch by an **AI Autonomous Software Engineering Agent**.

**Booom** is a modern, feature-rich web application built with **Vue 3** and **Tailwind CSS** that allows developers to inspect any public GitHub repository in depth.

---

## 🛠️ Tech Stack

- **Framework:** [Vue 3](https://vuejs.org/) (Composition API with `<script setup>`)
- **Build Tool:** [Vite](https://vite.dev/) with `@tailwindcss/vite`
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/) & `@tailwindcss/typography`
- **Language:** TypeScript
- **State & Storage:** LocalStorage for search history & reactive component state
- **API:** GitHub REST API (Repositories, Languages, README HTML, Commits, Contributors, Releases, Issues, Git Trees, Licenses)

---

## ✨ Implemented Features & Architecture

1. **Repository Search & History:**
   - Search input supporting `owner/repo` format with quick-select shortcuts for popular repositories (`vuejs/core`, `facebook/react`, `tailwindlabs/tailwindcss`, `torvalds/linux`).
   - Recent search history persisted in `localStorage` for quick one-click re-inspection.

2. **Comprehensive Dashboard & Metrics:**
   - Owner avatar, repo description, topics/tags, license badge, default branch.
   - Core metrics: Stars, Forks, Open Issues, Watchers, Subscribers, and Network count.
   - Official GitHub language dot color breakdown with percentage calculation and visual progress bar.

3. **Multi-Tab Inspector:**
   - **Overview:** Core stats, language breakdown, timeline (created/updated dates).
   - **README:** Rendered Markdown documentation with automatic relative image/link URL rewriting to GitHub raw content.
   - **Commits:** Feed of recent commit hashes, messages, authors, and timestamps.
   - **Contributors:** Top contributors grid with avatars and contribution counts.
   - **Releases:** Releases and version tags explorer.
   - **Issues:** Open issues & pull requests explorer with colored GitHub label tags.
   - **Files:** Code tree browser with real-time file/folder search and filtering.

4. **Interactive Modal:**
   - **License Viewer:** Modal displaying repository license metadata, SPDX ID, and full legal text.

5. **Theme Customizer & Polish:**
   - Instant Dark Mode / Light Mode toggle.
   - Dynamic accent color selector (Emerald, Indigo, Violet, Rose, Amber).
   - "Copy Summary" button to copy a formatted Markdown summary to the clipboard.

---

## 🚀 Project Setup & Development

### 1. Install Dependencies
```bash
npm install
```

### 2. Run Development Server
```bash
npm run dev
```

### 3. Build for Production
```bash
npm run build
```

### 4. Type-Checking
```bash
npm run type-check
```

---

## 🌐 Deploying to GitHub Pages

This project includes a pre-configured GitHub Actions workflow (`.github/workflows/deploy.yml`) and Vite relative base configuration (`base: './'`).

To deploy on GitHub Pages:
1. Push your repository to GitHub.
2. Go to your GitHub repository **Settings** -> **Pages**.
3. Under **Build and deployment**, select **Source** as **GitHub Actions**.
4. Push a commit or trigger the action; GitHub Actions will automatically build and deploy your app!
