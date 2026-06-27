<script setup lang="ts">
const projects = [
  {
    title: "Service Management System",
    tech: "Python · FastAPI · Vue 3 · SQLite · Docker",
    desc: "Full-stack service desk platform for municipal government. Handles ticket lifecycle, SLA tracking, asset management, and real-time dashboard with 350+ active users.",
    highlights: ["Role-based access control", "SLA engine with escalations", "Automated reporting & BI dashboard"],
    href: "#"
  },
  {
    title: "Automation CLI Toolkit",
    tech: "Python · Click · SQLite · Paramiko",
    desc: "Network and infrastructure automation suite. Automates backup rotation, server health checks, TLS certificate renewal, and generates compliance reports.",
    highlights: ["15+ automation routines", "Reduced manual ops by 80%", "PCI-compliant audit trails"],
    href: "#"
  },
  {
    title: "Real-Time Infrastructure Dashboard",
    tech: "Vue 3 · WebSocket · Node.js · Chart.js",
    desc: "Live monitoring dashboard for server fleet. Displays CPU, memory, disk, network metrics with WebSocket push and historical trend analysis.",
    highlights: ["Sub-second metric refresh", "Custom alerting rules", "20+ metric visualizations"],
    href: "#"
  }
]

const skills = [
  { name: "Python", level: 5 },
  { name: "Vue.js / Vite", level: 5 },
  { name: "Node.js", level: 4 },
  { name: "TypeScript", level: 4 },
  { name: "SQL Server", level: 4 },
  { name: "MariaDB / SQLite", level: 4 },
  { name: "Docker", level: 4 },
  { name: "REST APIs", level: 5 },
  { name: "Git / CI/CD", level: 4 },
  { name: "Network / Infra", level: 4 },
]
</script>

<template>
  <div class="min-h-screen">
    <!-- Nav -->
    <nav class="fixed top-0 w-full bg-gray-950/80 backdrop-blur-lg border-b border-gray-800 z-50">
      <div class="max-w-5xl mx-auto px-6 h-14 flex items-center justify-between">
        <span class="font-semibold text-white">JC</span>
        <div class="flex gap-6 text-sm">
          <a href="#projects" class="hover:text-indigo-400 transition-colors">Projects</a>
          <a href="#skills" class="hover:text-indigo-400 transition-colors">Skills</a>
          <a href="#experience" class="hover:text-indigo-400 transition-colors">Experience</a>
          <a href="#contact" class="hover:text-indigo-400 transition-colors">Contact</a>
        </div>
      </div>
    </nav>

    <!-- Hero -->
    <section class="pt-32 pb-16 px-6">
      <div class="max-w-3xl mx-auto text-center">
        <p class="text-indigo-400 text-sm font-medium mb-3">IT DIRECTOR & FULL-STACK ENGINEER</p>
        <h1 class="text-5xl md:text-6xl font-bold text-white leading-tight mb-4">
          Jonathas<br><span class="gradient-text">Catão</span>
        </h1>
        <p class="text-lg text-gray-400 max-w-xl mx-auto mb-8">
          IT Director at a municipal government, leading a 9-person team across development, infrastructure, and networks. Full-stack engineer specializing in Python, Vue.js, and distributed systems.
        </p>
        <div class="flex gap-4 justify-center">
          <a href="#projects" class="px-6 py-3 bg-indigo-600 hover:bg-indigo-500 text-white rounded-lg font-medium transition-colors">
            View Projects
          </a>
          <a href="#contact" class="px-6 py-3 border border-gray-700 hover:border-indigo-500 text-gray-300 rounded-lg font-medium transition-colors">
            Contact
          </a>
        </div>
      </div>
    </section>

    <!-- Projects -->
    <section id="projects" class="py-20 px-6 bg-gray-900/50">
      <div class="max-w-5xl mx-auto">
        <h2 class="text-3xl font-bold text-white mb-2">Projects</h2>
        <p class="text-gray-400 mb-10">Real-world systems I've architected and built.</p>
        <div class="grid md:grid-cols-3 gap-6">
          <article v-for="p in projects" :key="p.title" class="bg-gray-900 border border-gray-800 rounded-xl p-6 hover:border-indigo-500/50 transition-colors flex flex-col">
            <h3 class="text-lg font-semibold text-white mb-1">{{ p.title }}</h3>
            <p class="text-indigo-400 text-xs font-mono mb-3">{{ p.tech }}</p>
            <p class="text-sm text-gray-400 mb-4 flex-1">{{ p.desc }}</p>
            <ul class="text-xs text-gray-500 space-y-1 mb-4">
              <li v-for="h in p.highlights" :key="h">▸ {{ h }}</li>
            </ul>
            <a :href="p.href" class="text-indigo-400 text-sm hover:text-indigo-300 font-medium">Source →</a>
          </article>
        </div>
      </div>
    </section>

    <!-- Skills -->
    <section id="skills" class="py-20 px-6">
      <div class="max-w-5xl mx-auto">
        <h2 class="text-3xl font-bold text-white mb-2">Skills</h2>
        <p class="text-gray-400 mb-10">Technologies I work with daily.</p>
        <div class="grid md:grid-cols-2 gap-4">
          <div v-for="s in skills" :key="s.name" class="flex items-center gap-3">
            <span class="text-sm font-medium text-white w-32">{{ s.name }}</span>
            <div class="flex-1 h-2 bg-gray-800 rounded-full overflow-hidden">
              <div class="h-full bg-gradient-to-r from-indigo-500 to-purple-500 rounded-full transition-all" :style="{ width: s.level * 20 + '%' }"></div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Experience -->
    <section id="experience" class="py-20 px-6 bg-gray-900/50">
      <div class="max-w-5xl mx-auto">
        <h2 class="text-3xl font-bold text-white mb-2">Experience</h2>
        <p class="text-gray-400 mb-10">Current role and background.</p>
        <div class="bg-gray-900 border border-gray-800 rounded-xl p-6 md:p-8">
          <div class="flex items-start justify-between mb-2">
            <div>
              <h3 class="text-xl font-semibold text-white">IT Director</h3>
              <p class="text-indigo-400 text-sm font-mono">Municipal Government · João Pessoa, PB</p>
            </div>
            <span class="text-xs text-gray-500 whitespace-nowrap">2020 – Present</span>
          </div>
          <ul class="text-sm text-gray-400 space-y-2 mt-4">
            <li>▸ Lead a 9-person team spanning development, infrastructure, and network operations</li>
            <li>▸ Architected internal systems serving 350+ municipal users (Python + Vue + SQL Server)</li>
            <li>▸ Manage IT strategy, budget, and vendor relationships for the entire organization</li>
            <li>▸ Implemented CI/CD pipelines, monitoring, and disaster recovery procedures</li>
          </ul>
        </div>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact" class="py-20 px-6">
      <div class="max-w-3xl mx-auto text-center">
        <h2 class="text-3xl font-bold text-white mb-4">Get in Touch</h2>
        <p class="text-gray-400 mb-8">Available for opportunities that match my skill set and experience.</p>
        <div class="flex gap-4 justify-center flex-wrap">
          <a href="mailto:jonathas@email.com" class="px-6 py-3 bg-indigo-600 hover:bg-indigo-500 text-white rounded-lg font-medium transition-colors">
            Email Me
          </a>
          <a href="#" class="px-6 py-3 border border-gray-700 hover:border-indigo-500 text-gray-300 rounded-lg font-medium transition-colors">
            LinkedIn
          </a>
          <a href="#" class="px-6 py-3 border border-gray-700 hover:border-indigo-500 text-gray-300 rounded-lg font-medium transition-colors">
            GitHub
          </a>
        </div>
        <p class="text-xs text-gray-600 mt-8">João Pessoa, PB · Brazil · English (Advanced)</p>
      </div>
    </section>

    <!-- Footer -->
    <footer class="border-t border-gray-800 py-6 text-center text-xs text-gray-600">
      © 2026 Jonathas Catão. Built with Vue 3 + Vite + Tailwind.
    </footer>
  </div>
</template>
