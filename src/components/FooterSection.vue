<template>
  <footer class="band footer">
    <div class="foot-grid pad">
      <div class="foot-brand">
        <img src="/title.svg" alt="SpoolSync" width="118" height="30" />
        <p>Local-first filament tracking software.</p>
        <a :href="ORG" target="_blank" rel="noopener" class="icon-btn" aria-label="SpoolSync on GitHub">
          <GithubIcon :size="16" />
        </a>
      </div>

      <div v-for="col in columns" :key="col.title" class="foot-col">
        <h3><span :class="['dot', col.dot]"></span>{{ col.title }}</h3>
        <ul>
          <li v-for="l in col.links" :key="l.label">
            <a :href="l.href" :target="l.ext ? '_blank' : null" :rel="l.ext ? 'noopener' : null">{{ l.label }}</a>
          </li>
        </ul>
      </div>
    </div>

    <div class="foot-bottom pad mono">
      <span>GPL-3.0 · SpoolSync contributors</span>
      <span>spool-sync.com</span>
    </div>
  </footer>
</template>

<script setup>
import GithubIcon from './GithubIcon.vue'
import { DOCS, GET_STARTED, ORG, REPO } from '../links.js'

const columns = [
  {
    title: 'Docs',
    dot: 'blue',
    links: [
      { label: 'Getting started', href: GET_STARTED },
      { label: 'User guide', href: `${DOCS}/guide/` },
      { label: 'Self-hosting', href: `${DOCS}/self-hosting/` },
      { label: 'API reference', href: `${DOCS}/reference/rest-api.html` },
    ],
  },
  {
    title: 'Ecosystem',
    dot: 'green',
    links: [
      { label: 'Web app', href: `${DOCS}/components/webapp.html` },
      { label: 'Mobile app', href: `${DOCS}/components/mobile.html` },
      { label: 'Prusa Connect Local plugin', href: `${DOCS}/components/connect-plugin.html` },
    ],
  },
  {
    title: 'Hardware',
    dot: 'violet',
    links: [
      { label: 'Overview', href: `${DOCS}/hardware/` },
      { label: 'ESP32 scale', href: `${DOCS}/hardware/esp32-scale.html` },
      { label: 'Spool Scale', href: `${DOCS}/hardware/spool-scale.html` },
    ],
  },
  {
    title: 'Project',
    dot: 'amber',
    links: [
      { label: 'Source code', href: REPO, ext: true },
      { label: 'All repositories', href: ORG, ext: true },
      { label: 'Contributing', href: `${DOCS}/development/contributing.html` },
      { label: 'Report an issue', href: `${REPO}/issues`, ext: true },
    ],
  },
]
</script>

<style scoped>
.footer { padding-top: 64px; }

.foot-grid {
  display: grid;
  grid-template-columns: 1.4fr repeat(4, 1fr);
  gap: 32px;
  padding-bottom: 64px;
}

.foot-brand img { height: 24px; width: auto; }
.foot-brand p { font-size: 13px; color: var(--text-3); margin: 14px 0 18px; }

.icon-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  border: 1px solid var(--line);
  border-radius: 8px;
  color: var(--text-2);
}
.icon-btn:hover { color: var(--text); border-color: #3a3a3a; }

.foot-col h3 {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  font-weight: 500;
  margin-bottom: 16px;
}
.foot-col ul { list-style: none; display: grid; gap: 10px; }
.foot-col a { font-size: 13px; color: var(--text-2); }
.foot-col a:hover { color: var(--text); }

.foot-bottom {
  display: flex;
  justify-content: space-between;
  padding-top: 18px;
  padding-bottom: 18px;
  border-top: 1px solid var(--line-soft);
  font-size: 11px;
  color: var(--text-3);
}

@media (max-width: 900px) {
  .foot-grid { grid-template-columns: 1fr 1fr; }
  .foot-brand { grid-column: span 2; }
}
</style>
