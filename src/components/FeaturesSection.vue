<template>
  <section id="features" class="band features" aria-label="Features">
    <aside class="rail">
      <nav class="rail-nav" aria-label="Features">
        <a
          v-for="t in topics"
          :key="t.id"
          :href="`#${t.id}`"
          :class="{ active: active === t.id }"
        >
          <span class="rail-dot"></span>{{ t.label }}
        </a>
      </nav>
    </aside>

    <div class="blocks">
      <!-- 1. Weighing ------------------------------------------------------>
      <article id="weighing" class="block">
        <div class="copy">
          <h2 class="h2">Every gram,<span class="dim">accounted for.</span></h2>
          <p class="lede">
            Put a spool on an ESP32 scale and its weight shows up in SpoolSync as it
            changes. No scale? A Bluetooth kitchen scale or a number typed by hand
            does the same job.
          </p>
          <p class="lede">
            Each filament type has a reorder threshold. When a spool drops below it,
            it's marked <strong>reorder needed</strong> and lands on the dashboard
            before it runs out mid-print.
          </p>
        </div>
        <div class="visual">
          <div class="scales">
            <div v-for="s in scales" :key="s.name" class="scale">
              <div class="scale-top">
                <span class="mono">{{ s.name }}</span>
                <span :class="['mono', 'scale-state', s.state]">{{ s.stateLabel }}</span>
              </div>
              <div class="scale-num">{{ s.grams }}<small> g</small></div>
              <div class="dots-bar" :style="{ '--fill': s.grams / 10 + '%', '--c': s.color }"></div>
              <div class="scale-foot mono">{{ s.spool }}</div>
            </div>
          </div>
        </div>
      </article>

      <!-- 2. Printers ------------------------------------------------------>
      <article id="printers" class="block flip">
        <div class="copy">
          <h2 class="h2">What's loaded,<span class="dim">in every slot.</span></h2>
          <p class="lede">
            Connect printers through PrusaLink or the Prusa Connect Local plugin.
            SpoolSync shows which spool sits in each slot, follows the job, and
            records the filament each print used.
          </p>
          <p class="lede">
            Integrations are plain configs on your server. They extend SpoolSync, and
            your inventory never depends on them.
          </p>
          <a :href="`${DOCS}/guide/printers.html`" class="link-arrow">Printers in the docs →</a>
        </div>
        <div class="visual">
          <div class="printer">
            <div class="printer-head">
              <div>
                <div class="printer-name">workshop-xl</div>
                <div class="printer-sub mono">Prusa Connect Local · 5 tools</div>
              </div>
              <span class="pill"><span class="dot green"></span>Printing</span>
            </div>
            <div class="job">
              <div class="job-row mono">
                <span>gearbox_housing.bgcode</span><span>62%</span>
              </div>
              <div class="job-bar"><span style="width: 62%"></span></div>
            </div>
            <ul class="slots">
              <li v-for="t in tools" :key="t.slot">
                <span class="slot mono">{{ t.slot }}</span>
                <span class="swatch" :style="{ background: t.color }"></span>
                <span class="slot-name">{{ t.name }}</span>
                <span class="slot-g mono">{{ t.grams }} g</span>
              </li>
            </ul>
            <div class="printer-foot mono">
              <span class="dot blue"></span> last print used 38.6 g of PETG Signal Orange
            </div>
          </div>
        </div>
      </article>

      <!-- 3. Local-first --------------------------------------------------->
      <article id="local-first" class="block">
        <div class="copy">
          <h2 class="h2">Your inventory,<span class="dim">on your network.</span></h2>
          <p class="lede">
            The server, the database and the web app all run on a machine you control:
            a home server, a NAS or a small PC. SpoolSync keeps working when the
            internet doesn't.
          </p>
          <p class="lede">
            Data leaves your network only for the integrations you set up and for
            filament catalogue lookups. Back it up, move it, or read it straight from
            PostgreSQL. It's yours.
          </p>
        </div>
        <div class="visual">
          <div class="flow">
            <div class="flow-head mono">
              <span class="tag">home network</span>
              <span class="flow-addr">192.168.1.20</span>
            </div>
            <ol class="flow-steps">
              <li>
                <div class="flow-title">Browser, phone and scales</div>
                <div class="flow-checks mono">
                  <span>web app</span><span>NFC tags</span><span>ESP32 readings</span>
                </div>
              </li>
              <li>
                <div class="flow-title">SpoolSync server <span class="mono flow-note">docker compose</span></div>
                <div class="flow-checks mono">
                  <span>REST API</span><span>live updates</span><span>integrations</span>
                </div>
              </li>
              <li>
                <div class="flow-title">PostgreSQL <span class="mono flow-note">your disk</span></div>
                <div class="flow-checks mono">
                  <span>spools</span><span>history</span><span>backups</span>
                </div>
              </li>
            </ol>
            <div class="flow-foot mono">
              <span><b>cloud account</b> none</span>
              <span><b>subscription</b> none</span>
              <span><b>telemetry</b> none</span>
            </div>
          </div>
        </div>
      </article>

      <!-- 4. Access -------------------------------------------------------->
      <article id="access" class="block flip">
        <div class="copy">
          <h2 class="h2">Shared with<span class="dim">the right people.</span></h2>
          <p class="lede">
            Give everyone in the workshop an account. Roles decide who can only look,
            who can edit spools and who runs the server.
          </p>
          <p class="lede">
            Sign in through your own identity provider with OpenID Connect, such as
            Authentik or Keycloak, and hand scripts a scoped API token instead of a
            password.
          </p>
          <a :href="`${DOCS}/guide/users-and-access.html`" class="link-arrow">Users and access →</a>
        </div>
        <div class="visual">
          <div class="code-card">
            <div class="code-tabs mono">
              <span class="on">role: Editor</span><span>sso: oidc</span>
            </div>
            <dl class="kv mono">
              <dt>members</dt><dd>"alex", "sam"</dd>
              <dt>spools</dt><dd>["view", "create", "edit"]</dd>
              <dt>printers</dt><dd>["view", "edit"]</dd>
              <dt>storage</dt><dd>["view", "edit"]</dd>
              <dt>users</dt><dd class="no">[]</dd>
              <dt>settings</dt><dd class="no">[]</dd>
            </dl>
            <div class="code-foot mono">
              <span class="dot green"></span> signed in with your identity provider · groups mapped to roles
            </div>
          </div>
        </div>
      </article>

      <!-- 5. Open source --------------------------------------------------->
      <article id="open-source" class="block">
        <div class="copy">
          <h2 class="h2">Open source,<span class="dim">all of it.</span></h2>
          <p class="lede">
            GPL-3.0 licensed and built in public. There are no paid tiers or locked
            features: the SpoolSync you install is the whole SpoolSync.
          </p>
          <div class="copy-actions">
            <a :href="ORG" target="_blank" rel="noopener" class="btn btn-line">View the source</a>
            <a :href="`${DOCS}/development/`" class="btn btn-line">Contribute</a>
          </div>
        </div>
        <div class="visual">
          <div class="repos">
            <a v-for="r in repos" :key="r.name" :href="`${ORG}/${r.name}`" target="_blank" rel="noopener" class="repo">
              <div class="repo-top mono">Spool-Sync/{{ r.name }} <span>↗</span></div>
              <p>{{ r.desc }}</p>
              <div class="repo-meta mono">{{ r.meta }}</div>
            </a>
          </div>
        </div>
      </article>
    </div>
  </section>
</template>

<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'
import { DOCS, ORG } from '../links.js'

const topics = [
  { id: 'weighing', label: 'Weighing' },
  { id: 'printers', label: 'Printers' },
  { id: 'local-first', label: 'Local-first' },
  { id: 'access', label: 'Access' },
  { id: 'open-source', label: 'Open source' },
]

const scales = [
  { name: 'shelf-a / ch1', state: 'live', stateLabel: 'live', grams: 742, color: 'var(--blue)', spool: 'PLA · Galaxy Black' },
  { name: 'shelf-a / ch2', state: 'low', stateLabel: 'reorder', grams: 96, color: 'var(--pink)', spool: 'PLA · Mint' },
  { name: 'dryer / ch1', state: 'idle', stateLabel: 'idle', grams: 487, color: 'var(--text-3)', spool: 'ASA · Lipstick Red' },
]

const tools = [
  { slot: 'T1', name: 'PLA Galaxy Black', grams: 742, color: '#2b2b33' },
  { slot: 'T2', name: 'PETG Signal Orange', grams: 279, color: '#ff7a1a' },
  { slot: 'T3', name: 'PLA Ocean Blue', grams: 905, color: '#3a7bff' },
  { slot: 'T4', name: 'TPU 95A Natural', grams: 260, color: '#e9e3d3' },
  { slot: 'T5', name: 'empty', grams: '—', color: 'transparent' },
]

const repos = [
  { name: 'SpoolSync-App', desc: 'The server, REST API and web app.', meta: 'Node.js · Vue 3 · PostgreSQL' },
  { name: 'mobile', desc: 'The companion app for NFC tags at the shelf.', meta: 'iOS · Android not tested yet' },
  { name: 'docs', desc: 'This project’s documentation site.', meta: 'VuePress · OpenAPI' },
]

const active = ref('weighing')
let observer
onMounted(() => {
  observer = new IntersectionObserver(
    (entries) => entries.forEach((e) => { if (e.isIntersecting) active.value = e.target.id }),
    { rootMargin: '-45% 0px -50% 0px' },
  )
  topics.forEach((t) => observer.observe(document.getElementById(t.id)))
})
onBeforeUnmount(() => observer?.disconnect())
</script>

<style scoped>
.features {
  display: grid;
  grid-template-columns: 200px 1fr;
}

/* Sticky topic list ------------------------------------------------------- */
.rail { border-right: 1px solid var(--line-soft); }
.rail-nav {
  position: sticky;
  top: 64px;
  display: flex;
  flex-direction: column;
  gap: 4px;
  padding: 40px 24px;
}
.rail-nav a {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 6px 0;
  font-size: 13px;
  color: var(--text-3);
  transition: color 0.15s;
}
.rail-nav a:hover { color: var(--text-2); }
.rail-nav a.active { color: var(--text); }
.rail-dot {
  width: 7px;
  height: 7px;
  border: 1px solid var(--text-3);
  border-radius: 2px;
  transition: all 0.2s;
}
.rail-nav a.active .rail-dot {
  background: var(--blue);
  border-color: var(--blue);
  transform: rotate(45deg);
  box-shadow: 0 0 10px rgb(102 153 255 / 60%);
}

/* Blocks ------------------------------------------------------------------ */
.block {
  display: grid;
  grid-template-columns: 1fr 1fr;
  border-bottom: 1px solid var(--line-soft);
  scroll-margin-top: 64px;
}
.block:last-child { border-bottom: 0; }
.block.flip .copy { order: 2; border-left: 1px solid var(--line-soft); }
.block.flip .visual { order: 1; border-left: 0; }

.copy { padding: 72px 48px; }
.copy .h2 { margin-bottom: 28px; }
.copy .lede { max-width: 460px; }
.copy .lede strong { color: var(--text); font-weight: 500; }
.copy .link-arrow { margin-top: 28px; }
.copy-actions { display: flex; gap: 10px; margin-top: 28px; flex-wrap: wrap; }

.visual {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 56px 40px;
  border-left: 1px solid var(--line-soft);
  background:
    radial-gradient(ellipse at 50% 120%, rgb(102 153 255 / 7%), transparent 60%),
    var(--bg);
}

.mono { font-family: var(--mono); }

/* Scales */
.scales { display: grid; gap: 12px; width: 100%; max-width: 440px; }
.scale {
  padding: 16px 18px;
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: 8px;
}
.scale-top { display: flex; justify-content: space-between; font-size: 11px; color: var(--text-2); }
.scale-state.live { color: var(--green); }
.scale-state.low { color: var(--pink); }
.scale-state.idle { color: var(--text-3); }
.scale-num { font-size: 30px; font-weight: 600; letter-spacing: -0.03em; margin: 6px 0 10px; }
.scale-num small { font-size: 14px; color: var(--text-3); font-weight: 400; }
.dots-bar {
  position: relative;
  height: 10px;
  background: radial-gradient(circle, #333 1px, transparent 1.4px) 0 0 / 5px 5px;
}
.dots-bar::after {
  content: '';
  position: absolute;
  inset: 0;
  width: var(--fill);
  background: radial-gradient(circle, var(--c) 1.3px, transparent 1.7px) 0 0 / 5px 5px;
}
.scale-foot { font-size: 11px; color: var(--text-3); margin-top: 10px; }

/* Printer */
.printer {
  width: 100%;
  max-width: 460px;
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: 10px;
  overflow: hidden;
}
.printer-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 18px;
  border-bottom: 1px solid var(--line);
}
.printer-name { font-weight: 600; }
.printer-sub { font-size: 11px; color: var(--text-3); margin-top: 2px; }
.pill {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  color: var(--green);
  border: 1px solid rgb(62 207 142 / 25%);
  background: rgb(62 207 142 / 8%);
  border-radius: 99px;
  padding: 3px 10px;
}
.job { padding: 14px 18px; border-bottom: 1px solid var(--line); }
.job-row { display: flex; justify-content: space-between; font-size: 12px; color: var(--text-2); }
.job-bar { height: 4px; background: var(--line); border-radius: 2px; margin-top: 8px; overflow: hidden; }
.job-bar span { display: block; height: 100%; background: var(--blue); }
.slots { list-style: none; }
.slots li {
  display: grid;
  grid-template-columns: 28px 14px 1fr auto;
  align-items: center;
  gap: 10px;
  padding: 10px 18px;
  border-bottom: 1px solid var(--line-soft);
  font-size: 13px;
}
.slot { font-size: 11px; color: var(--text-3); }
.swatch { width: 12px; height: 12px; border-radius: 50%; border: 1px solid rgb(255 255 255 / 15%); }
.slot-g { font-size: 12px; color: var(--text-2); }
.printer-foot { display: flex; align-items: center; gap: 8px; padding: 12px 18px; font-size: 11px; color: var(--text-3); }

/* Local-first flow */
.flow {
  width: 100%;
  max-width: 460px;
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: 10px;
}
.flow-head {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 16px;
  border-bottom: 1px solid var(--line);
  font-size: 12px;
}
.tag {
  color: var(--green);
  background: rgb(62 207 142 / 10%);
  border-radius: 4px;
  padding: 2px 8px;
}
.flow-addr { margin-left: auto; color: var(--text-3); }
.flow-steps { list-style: none; padding: 18px 16px 6px 34px; position: relative; }
.flow-steps::before {
  content: '';
  position: absolute;
  left: 21px;
  top: 26px;
  bottom: 34px;
  width: 1px;
  background: var(--line);
}
.flow-steps li { position: relative; padding-bottom: 18px; }
.flow-steps li::before {
  content: '';
  position: absolute;
  left: -18px;
  top: 5px;
  width: 9px;
  height: 9px;
  border: 1px solid var(--text-3);
  border-radius: 50%;
  background: var(--panel);
}
.flow-title { font-size: 14px; font-weight: 500; }
.flow-note { font-size: 11px; color: var(--text-3); font-weight: 400; margin-left: 6px; }
.flow-checks { display: flex; flex-wrap: wrap; gap: 6px 14px; margin-top: 6px; font-size: 11px; color: var(--text-3); }
.flow-checks span::before { content: '✓ '; color: var(--green); }
.flow-foot {
  display: flex;
  flex-wrap: wrap;
  gap: 8px 18px;
  padding: 12px 16px;
  border-top: 1px solid var(--line);
  font-size: 11px;
  color: var(--text-3);
}
.flow-foot b { color: var(--text-2); font-weight: 400; margin-right: 4px; }

/* Access */
.code-card {
  width: 100%;
  max-width: 460px;
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: 10px;
  overflow: hidden;
}
.code-tabs { display: flex; gap: 4px; padding: 10px 12px; border-bottom: 1px solid var(--line); font-size: 12px; }
.code-tabs span { padding: 3px 8px; border-radius: 4px; color: var(--text-3); }
.code-tabs .on { color: var(--green); background: rgb(62 207 142 / 10%); }
.kv { display: grid; grid-template-columns: 90px 1fr; gap: 10px 14px; padding: 18px 18px; font-size: 12px; }
.kv dt { color: var(--text-3); }
.kv dd { color: #c9d4ff; }
.kv dd.no { color: var(--text-3); }
.code-foot { display: flex; align-items: center; gap: 8px; padding: 12px 18px; border-top: 1px solid var(--line); font-size: 11px; color: var(--text-3); }

/* Repos */
.repos { display: grid; gap: 12px; width: 100%; max-width: 440px; }
.repo {
  display: block;
  padding: 16px 18px;
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: 8px;
  transition: border-color 0.15s;
}
.repo:hover { border-color: #3a3a3a; }
.repo-top { display: flex; justify-content: space-between; font-size: 12px; }
.repo-top span { color: var(--text-3); }
.repo p { font-size: 13px; color: var(--text-2); margin: 6px 0 10px; }
.repo-meta { font-size: 11px; color: var(--text-3); }

@media (max-width: 1100px) {
  .features { grid-template-columns: 1fr; }
  .rail { display: none; }
}
@media (max-width: 900px) {
  .block, .block.flip { grid-template-columns: 1fr; }
  .block.flip .copy { order: 1; border-left: 0; }
  .block.flip .visual { order: 2; }
  .visual { border-left: 0; border-top: 1px solid var(--line-soft); padding: 40px 22px; }
  .copy { padding: 56px 22px; }
}
</style>
