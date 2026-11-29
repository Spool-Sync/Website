<template>
  <section class="hero" aria-labelledby="hero-title">
    <div class="hero-dots halftone" aria-hidden="true"></div>

    <div class="hero-head pad">
      <h1 id="hero-title" class="display hero-title">
        Filament tracking<br />
        <span class="dim">that stays at home.</span>
      </h1>

      <div class="hero-row">
        <p class="hero-sub">
          Free and open source. SpoolSync runs on your own server and tracks every
          spool, its weight, where it's stored and which printer it's loaded in. No
          cloud account, no subscription.
        </p>
        <div class="hero-actions">
          <a :href="GET_STARTED" class="btn btn-light">Get started</a>
          <a :href="REPO" target="_blank" rel="noopener" class="btn btn-line">
            <GithubIcon />
            Star on GitHub
          </a>
        </div>
      </div>
    </div>

    <div class="hero-stage pad">
      <div class="stage">
        <div class="stage-chip">
          <span class="chip-tag">GPL-3.0</span>
          <span class="chip-text">Local-first · self-hosted</span>
        </div>

        <div class="window">
          <div class="window-bar">
            <span class="window-url mono">spoolsync.local/dashboard</span>
            <span class="window-meta mono"><span class="dot green"></span> your network</span>
          </div>
          <img
            src="/screenshots/dashboard.webp"
            alt="The SpoolSync dashboard: spool counts, low stock, printers and recent activity"
            width="1280"
            height="800"
            fetchpriority="high"
          />
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import GithubIcon from './GithubIcon.vue'
import { GET_STARTED, REPO } from '../links.js'
</script>

<style scoped>
.hero {
  position: relative;
  overflow: hidden;
  padding-top: 72px;
}

.hero-dots {
  height: 620px;
  mask-image: radial-gradient(ellipse 60% 70% at 70% 30%, #000 0%, transparent 70%);
  -webkit-mask-image: radial-gradient(ellipse 60% 70% at 70% 30%, #000 0%, transparent 70%);
  opacity: 0.55;
}

.hero-head { position: relative; }

.hero-title {
  font-size: clamp(48px, 8.4vw, 112px);
  max-width: 13ch;
}

.hero-row {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 32px;
  margin-top: 40px;
}

.hero-sub {
  max-width: 460px;
  color: var(--text-2);
  font-size: 16px;
  line-height: 1.6;
}

.hero-actions { display: flex; gap: 10px; flex-wrap: wrap; }

.hero-stage {
  position: relative;
  margin-top: 56px;
  padding-bottom: 72px;
  perspective: 2400px;
}

.stage {
  position: relative;
  transform: rotateX(7deg);
  transform-origin: 50% 0;
}

.stage-chip {
  position: absolute;
  top: -18px;
  left: 28px;
  z-index: 2;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 6px 12px 6px 6px;
  background: #111;
  border: 1px solid var(--line);
  border-radius: 6px;
  font-size: 12px;
}
.chip-tag {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--amber);
  background: rgb(245 181 68 / 10%);
  border: 1px solid rgb(245 181 68 / 25%);
  border-radius: 4px;
  padding: 2px 6px;
}
.chip-text { color: var(--text-2); }

.window {
  border: 1px solid var(--line);
  border-radius: 12px;
  overflow: hidden;
  background: var(--panel);
  box-shadow:
    0 0 0 6px rgb(255 255 255 / 2%),
    0 40px 120px -20px rgb(0 0 0 / 80%),
    0 0 120px -40px rgb(102 153 255 / 35%);
}

.window-bar {
  display: flex;
  align-items: center;
  gap: 10px;
  position: relative;
  height: 38px;
  padding: 0 14px;
  border-bottom: 1px solid var(--line);
  background: #111;
}
.window-url { flex: 1; text-align: center; font-size: 12px; color: var(--text-2); }
.window-meta { position: absolute; right: 14px; display: inline-flex; align-items: center; gap: 6px; font-size: 11px; color: var(--text-3); }

.window img { width: 100%; height: auto; }

@media (max-width: 900px) {
  .hero { padding-top: 48px; }
  .hero-row { flex-direction: column; align-items: flex-start; }
  .stage { transform: none; }
  .window-meta, .window-url { display: none; }
}
</style>
