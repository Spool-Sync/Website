<template>
  <section class="band resources" aria-labelledby="resources-title">
    <h2 id="resources-title" class="h2 pad res-title">
      Everything else<span class="dim">you need to run it.</span>
    </h2>

    <div class="bento">
      <div class="cell docs">
        <span class="eyebrow">docs.spool-sync.com</span>
        <h3><a :href="DOCS">Documentation</a></h3>
        <p>Install SpoolSync, learn the web app, and keep it running.</p>
        <ul class="list">
          <li v-for="l in docLinks" :key="l.label">
            <a :href="DOCS + l.path">{{ l.label }}<span>→</span></a>
          </li>
        </ul>
      </div>

      <a :href="`${DOCS}/reference/rest-api.html`" class="cell api">
        <span class="eyebrow">OpenAPI 3.1</span>
        <h3>API reference</h3>
        <p>Every endpoint, documented from the same spec your server serves at <code>/api/openapi.json</code>.</p>
        <div class="endpoints mono">
          <div v-for="e in endpoints" :key="e.path">
            <span :class="['verb', e.verb.toLowerCase()]">{{ e.verb }}</span>{{ e.path }}
          </div>
        </div>
      </a>

      <a :href="`${DOCS}/hardware/`" class="cell hw">
        <span class="eyebrow">hardware</span>
        <h3>Scales</h3>
        <p>Build an ESP32 scale for live weights, and follow the Spool Scale board as it grows.</p>
        <div class="tags mono"><span><i class="dot green"></i>ESP32</span><span><i class="dot blue"></i>HX711</span><span><i class="dot amber"></i>Spool Scale</span></div>
      </a>

      <a :href="`${DOCS}/components/mobile.html`" class="cell mobile">
        <span class="eyebrow">companion app</span>
        <h3>Mobile</h3>
        <p>Tap a spool's NFC tag at the shelf to open it, weigh it or link a new tag.</p>
        <div class="tags mono"><span><i class="dot green"></i>iOS</span><span><i class="dot"></i>Android not tested yet</span></div>
      </a>
    </div>
  </section>
</template>

<script setup>
import { DOCS } from '../links.js'

const docLinks = [
  { label: 'Getting started', path: '/guide/getting-started.html' },
  { label: 'User guide', path: '/guide/' },
  { label: 'Self-hosting', path: '/self-hosting/' },
  { label: 'Upgrading', path: '/self-hosting/upgrading.html' },
  { label: 'FAQ', path: '/guide/faq.html' },
]

const endpoints = [
  { verb: 'GET', path: '/api/v1/spools' },
  { verb: 'POST', path: '/api/v1/spools' },
  { verb: 'GET', path: '/api/v1/printers' },
  { verb: 'PUT', path: '/api/v1/spools/{spoolId}' },
]
</script>

<style scoped>
.res-title { padding-top: 96px; padding-bottom: 56px; }

.bento {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  grid-template-rows: auto auto;
  border-top: 1px solid var(--line-soft);
}

.cell {
  display: flex;
  flex-direction: column;
  padding: 32px;
  min-height: 240px;
  border-right: 1px solid var(--line-soft);
  border-bottom: 1px solid var(--line-soft);
  transition: background 0.2s;
}
a.cell:hover { filter: brightness(1.15); }
.cell h3 a:hover { text-decoration: underline; text-underline-offset: 4px; }
.cell h3 { font-size: 22px; font-weight: 500; letter-spacing: -0.02em; margin: 14px 0 8px; }
.cell p { color: var(--text-2); font-size: 14px; line-height: 1.6; max-width: 380px; }
.cell code { font-family: var(--mono); font-size: 12px; color: var(--text); }

.docs { grid-row: span 2; background: linear-gradient(180deg, #0c0f18, #0b0c10); }
.api { grid-column: span 2; border-right: 0; background: linear-gradient(180deg, #0b1310, #0a0d0b); }
.hw { background: linear-gradient(180deg, #100f17, #0c0b10); }
.mobile { border-right: 0; background: linear-gradient(180deg, #15110a, #0e0c09); }

.list { list-style: none; margin-top: auto; padding-top: 32px; }
.list a {
  display: flex;
  justify-content: space-between;
  padding: 12px 0;
  border-top: 1px solid var(--line);
  font-size: 14px;
  color: var(--text);
}
.list a span { color: var(--text-3); }
.list a:hover span { color: var(--text); }

.endpoints {
  margin-top: 22px;
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 8px 24px;
  max-width: 560px;
  font-size: 12px;
  color: var(--text-2);
}
.verb { display: inline-block; width: 46px; font-size: 11px; }
.verb.get { color: var(--green); }
.verb.post { color: var(--blue); }
.verb.put { color: var(--amber); }

.tags { display: flex; flex-wrap: wrap; gap: 6px 16px; margin-top: auto; padding-top: 24px; font-size: 11px; color: var(--text-3); }
.tags span { display: inline-flex; align-items: center; gap: 6px; }

@media (max-width: 900px) {
  .bento { grid-template-columns: 1fr; }
  .docs, .api { grid-row: auto; grid-column: auto; }
  .cell { border-right: 0; }
}
</style>
