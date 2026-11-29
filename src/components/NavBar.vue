<template>
  <header :class="['nav', { scrolled }]">
    <div class="frame nav-inner pad">
      <a href="#" class="nav-logo" aria-label="SpoolSync home">
        <img src="/title.svg" alt="SpoolSync" width="118" height="30" />
      </a>

      <nav class="nav-links" aria-label="Main">
        <a v-for="l in links" :key="l.label" :href="l.href">{{ l.label }}</a>
      </nav>

      <div class="nav-right">
        <a :href="repo" target="_blank" rel="noopener" class="btn btn-line nav-gh">
          <GithubIcon />
          GitHub
        </a>
        <button
          class="nav-burger"
          :aria-expanded="open"
          aria-controls="mobile-menu"
          aria-label="Menu"
          @click="open = !open"
        >
          <span></span><span></span>
        </button>
      </div>
    </div>

    <div v-if="open" id="mobile-menu" class="mobile-menu pad">
      <a v-for="l in links" :key="l.label" :href="l.href" @click="open = false">{{ l.label }}</a>
      <a :href="repo" target="_blank" rel="noopener">GitHub</a>
    </div>
  </header>
</template>

<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'
import GithubIcon from './GithubIcon.vue'
import { DOCS, REPO } from '../links.js'

const repo = REPO
const links = [
  { label: 'Docs', href: DOCS },
  { label: 'Features', href: '#features' },
  { label: 'Hardware', href: `${DOCS}/hardware/` },
  { label: 'API', href: `${DOCS}/reference/rest-api.html` },
  { label: 'Self-hosting', href: `${DOCS}/self-hosting/` },
]

const open = ref(false)
const scrolled = ref(false)
const onScroll = () => { scrolled.value = window.scrollY > 8 }
onMounted(() => window.addEventListener('scroll', onScroll, { passive: true }))
onBeforeUnmount(() => window.removeEventListener('scroll', onScroll))
</script>

<style scoped>
.nav {
  position: sticky;
  top: 0;
  z-index: 50;
  background: rgb(10 10 10 / 70%);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid transparent;
  transition: border-color 0.2s;
}
.nav.scrolled { border-bottom-color: var(--line-soft); }

.nav-inner {
  display: flex;
  align-items: center;
  gap: 36px;
  height: 64px;
  border-left-color: transparent;
  border-right-color: transparent;
}

.nav-logo img { height: 26px; width: auto; }

.nav-links { display: flex; gap: 26px; }
.nav-links a { font-size: 14px; color: var(--text-2); transition: color 0.15s; }
.nav-links a:hover { color: var(--text); }

.nav-right { margin-left: auto; display: flex; align-items: center; gap: 10px; }
.nav-gh { height: 34px; font-size: 13px; }

.nav-burger {
  display: none;
  flex-direction: column;
  justify-content: center;
  gap: 5px;
  width: 34px;
  height: 34px;
  background: none;
  border: 1px solid var(--line);
  border-radius: 6px;
  cursor: pointer;
  padding: 0 9px;
}
.nav-burger span { display: block; height: 1.5px; background: var(--text); }

.mobile-menu {
  display: flex;
  flex-direction: column;
  border-top: 1px solid var(--line-soft);
  padding-top: 8px;
  padding-bottom: 16px;
}
.mobile-menu a { padding: 10px 0; color: var(--text-2); border-bottom: 1px solid var(--line-soft); }

@media (max-width: 860px) {
  .nav-links, .nav-gh { display: none; }
  .nav-burger { display: flex; }
}
</style>
