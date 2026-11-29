<template>
  <section id="install" class="band install" aria-labelledby="install-title">
    <div class="install-copy pad">
      <h2 id="install-title" class="h2">Run it<span class="dim">on your own server.</span></h2>
      <p class="lede">
        Any machine with Docker: a home server, a NAS or a small PC. Docker Compose
        starts the whole stack, and Kubernetes works too.
      </p>

      <ol class="steps">
        <li v-for="(s, i) in steps" :key="s.title">
          <span class="num mono">{{ String(i + 1).padStart(2, '0') }}</span>
          <div>
            <div class="step-title">{{ s.title }}</div>
            <p>{{ s.text }}</p>
          </div>
        </li>
      </ol>

      <div class="actions">
        <a :href="GET_STARTED" class="btn btn-light">Read the install guide</a>
        <a :href="`${DOCS}/self-hosting/kubernetes.html`" class="btn btn-line">Kubernetes</a>
      </div>
    </div>

    <div class="install-visual">
      <div class="term">
        <div class="term-bar mono">
          <span class="on">stack</span><span>4 services</span>
          <span class="term-right"><span class="dot green"></span> healthy</span>
        </div>
        <ul class="svc mono">
          <li v-for="s in services" :key="s.name">
            <span class="dot green"></span>
            <span class="svc-name">{{ s.name }}</span>
            <span class="svc-image">{{ s.image }}</span>
            <span class="svc-port">{{ s.port }}</span>
          </li>
        </ul>
        <div class="term-foot mono">
          <span class="mute">first start</span> administrator account created · password in the backend log
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { DOCS, GET_STARTED } from '../links.js'

const steps = [
  { title: 'Start the stack', text: 'Docker Compose brings up the web app, the backend, PostgreSQL and a Valkey cache.' },
  { title: 'Sign in', text: 'The first start creates an administrator account and prints its password once.' },
  { title: 'Add your spools', text: 'Pick a filament from the catalogue, weigh the spool and give it a place on the shelf.' },
]

const services = [
  { name: 'frontend', image: 'spoolsync-frontend', port: ':80' },
  { name: 'backend', image: 'spoolsync-backend', port: ':3000' },
  { name: 'postgres', image: 'postgres:16', port: 'internal' },
  { name: 'valkey', image: 'valkey:8', port: 'internal' },
]
</script>

<style scoped>
.install { display: grid; grid-template-columns: 5fr 6fr; }

.install-copy { padding-top: 80px; padding-bottom: 80px; border-right: 1px solid var(--line-soft); }
.install-copy .h2 { margin-bottom: 24px; }
.install-copy .lede { max-width: 440px; font-size: 16px; }

.steps { list-style: none; margin: 36px 0; display: grid; gap: 22px; }
.steps li { display: grid; grid-template-columns: 34px 1fr; }
.num { font-size: 11px; color: var(--text-3); padding-top: 3px; }
.step-title { font-size: 14px; font-weight: 500; }
.steps p { font-size: 13px; color: var(--text-2); margin-top: 4px; max-width: 380px; line-height: 1.55; }

.actions { display: flex; gap: 10px; flex-wrap: wrap; }

.install-visual {
  display: flex;
  align-items: center;
  padding: 56px var(--pad);
  background: #070707;
}

.term {
  width: 100%;
  background: #0c0c0c;
  border: 1px solid var(--line);
  border-radius: 10px;
  overflow: hidden;
  font-size: 12px;
}
.term-bar {
  display: flex;
  gap: 18px;
  padding: 12px 16px;
  border-bottom: 1px solid var(--line);
  color: var(--text-3);
}
.term-bar .on { color: var(--text); border-bottom: 1px solid var(--text); padding-bottom: 10px; margin-bottom: -13px; }
.term-right { margin-left: auto; display: inline-flex; align-items: center; gap: 6px; color: var(--green); }

.svc { list-style: none; padding: 10px 0; }
.svc li {
  display: grid;
  grid-template-columns: 14px 90px 1fr auto;
  align-items: center;
  gap: 10px;
  padding: 10px 16px;
}
.svc-name { color: var(--text); }
.svc-image { color: #93a8d8; }
.svc-port { color: var(--text-3); }

.term-foot { padding: 12px 16px; border-top: 1px solid var(--line); color: var(--text-2); }
.mute { color: var(--amber); margin-right: 8px; }

@media (max-width: 900px) {
  .install { grid-template-columns: 1fr; }
  .install-copy { border-right: 0; padding-top: 56px; padding-bottom: 40px; }
  .svc li { grid-template-columns: 14px 80px 1fr; }
  .svc-port { display: none; }
}
</style>
