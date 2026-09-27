<script setup lang="ts">
import { onMounted, ref } from 'vue'
import { t } from '../i18n'

interface Project {
  emoji: string
  name: string
  zh: string
  en: string
  tech: string[]
  url: string
  date?: string
}

const projects: Project[] = [
  {
    emoji: '🪟',
    name: 'nt-kernel-pocs',
    zh: 'Windows 内核实验室：进程监控 / 内存读写 / ETW 仪表盘 / 文件过滤四个驱动级 PoC，全部 MSVC 实测编译通过。',
    en: 'Windows kernel driver research & compile-verified PoCs: process creation callbacks, memory RW, ETW live dashboard, and minifilter.',
    tech: ['C', 'C++', 'WDK', 'Kernel'],
    url: 'https://github.com/kormorsa/nt-kernel-pocs',
    date: '2025',
  },
  {
    emoji: '🔓',
    name: 'appsec-order-lab',
    zh: '故意留漏洞的 Web 靶场：3 个真实漏洞（硬编码凭证 / IDOR / 默认管理员密码），附攻击复现与修复分支。',
    en: 'Intentionally vulnerable web ordering lab — 3 real vulnerabilities with exploit walkthroughs and remediation branches.',
    tech: ['Security', 'React', 'ASP.NET Core', 'Docker'],
    url: 'https://github.com/kormorsa/appsec-order-lab',
    date: '2026-08',
  },
  {
    emoji: '🧩',
    name: 'korm-cms',
    zh: '开源无头 CMS：ASP.NET Core + React，REST / GraphQL 双 API，内置可视化页面设计器。',
    en: 'Open-source headless CMS: ASP.NET Core + React, dual REST / GraphQL APIs, built-in visual page builder.',
    tech: ['C#', 'ASP.NET Core', 'React', 'GraphQL'],
    url: 'https://github.com/kormorsa/korm-cms',
    date: '2025',
  },
  {
    emoji: '🎬',
    name: 'stream-bed',
    zh: '轻量自托管视频流服务：流式分片上传、HTTP 206 Range 分段秒播、独立分享播放页，Vue 3 + 零依赖 Node 单容器。',
    en: 'Lightweight self-hosted video streaming server — chunked uploads, Range/206 playback, shareable player pages. Vue 3 + zero-dep Node.',
    tech: ['Vue 3', 'Node.js', 'Docker', 'Streaming'],
    url: 'https://github.com/kormorsa/stream-bed',
    date: '2026-08',
  },
  {
    emoji: '🥗',
    name: 'quickmeal-stack',
    zh: '全栈订餐应用：React 19 + TypeScript 前端，ASP.NET Core 9 无头后端，SQLite，单容器 Docker 部署。',
    en: 'Full-stack food-ordering web app: React 19 + TypeScript storefront, ASP.NET Core 9 headless backend, SQLite, single-container Docker.',
    tech: ['React 19', 'TypeScript', 'ASP.NET Core', 'Docker'],
    url: 'https://github.com/kormorsa/quickmeal-stack',
    date: '2026-08',
  },
  {
    emoji: '📝',
    name: 'dev-notes',
    zh: '技术笔记与研究博客：Vue 3 + TypeScript + Vite 驱动的 Markdown 笔记站。',
    en: 'Engineering notes and security research blog built with Vue 3, TypeScript, and Vite.',
    tech: ['Vue 3', 'TypeScript', 'Vite', 'GitHub Pages'],
    url: 'https://github.com/kormorsa/dev-notes',
    date: '2026-08',
  },
]

const projectList = ref<Project[]>(projects)

onMounted(async () => {
  try {
    const res = await fetch(`${import.meta.env.BASE_URL}api/projects`)
    if (res.ok) {
      const data = await res.json()
      if (Array.isArray(data) && data.length) projectList.value = data
    }
  } catch {
    /* static mirror: keep bundled list */
  }
})
</script>

<template>
  <div>
    <h1 class="page-title">{{ t('项目', 'Projects') }}</h1>
    <div class="project-grid">
      <div
        v-for="(p, i) in projectList"
        :key="p.name"
        class="glass-card project-card"
        :style="{ animationDelay: 0.08 + i * 0.08 + 's' }"
      >
        <div class="project-head">
          <span class="project-emoji">{{ p.emoji }}</span>
          <h2 class="project-name">{{ p.name }}</h2>
          <span v-if="p.date" class="project-date">{{ p.date }}</span>
        </div>
        <p class="project-desc">{{ t(p.zh, p.en) }}</p>
        <div class="project-tech">
          <span v-for="tech in p.tech" :key="tech" class="tech-chip">{{ tech }}</span>
        </div>
        <a :href="p.url" target="_blank" rel="noopener" class="project-link">{{ t('查看 →', 'View →') }}</a>
      </div>
    </div>
  </div>
</template>
