<template>
  <section class="band statement" aria-label="What SpoolSync is">
    <p class="statement-text pad">
      SpoolSync is free, open-source filament tracking software,
      <span class="dim">whether you run one printer on a desk or a shelf of them in the garage.</span>
    </p>

    <div class="spools" aria-hidden="true">
      <div class="track">
        <div v-for="(s, i) in [...spools, ...spools]" :key="i" class="spool">
          <div class="spool-swatch" :style="{ '--c': s.color }">
            <svg viewBox="0 0 40 40" width="40" height="40">
              <circle cx="20" cy="20" r="18" fill="var(--c)" />
              <circle cx="20" cy="20" r="11" fill="none" stroke="rgb(0 0 0 / 25%)" stroke-width="1" />
              <circle cx="20" cy="20" r="6" fill="#0a0a0a" stroke="rgb(255 255 255 / 15%)" />
            </svg>
          </div>
          <div class="spool-info">
            <div class="spool-name">{{ s.name }}</div>
            <div class="spool-meta mono">{{ s.material }} · {{ s.left }} g</div>
          </div>
          <div class="spool-bar"><span :style="{ width: `${(s.left / 1000) * 100}%`, background: s.color }"></span></div>
        </div>
      </div>
    </div>

    <div class="materials" aria-hidden="true">
      <div class="track slow">
        <span v-for="(m, i) in [...materials, ...materials]" :key="i">{{ m }}</span>
      </div>
    </div>

    <div class="works pad">
      <p class="works-label mono">works with</p>
      <ul class="works-list">
        <li v-for="w in works" :key="w.name">
          <span :class="['dot', w.dot]"></span>
          <span class="works-text">
            <span class="works-name">{{ w.name }}</span>
            <span class="works-kind mono">{{ w.kind }}</span>
          </span>
        </li>
      </ul>
    </div>
  </section>
</template>

<script setup>
const spools = [
  { name: 'Galaxy Black', material: 'PLA', left: 742, color: '#2b2b33' },
  { name: 'Signal Orange', material: 'PETG', left: 318, color: '#ff7a1a' },
  { name: 'Ocean Blue', material: 'PLA', left: 905, color: '#3a7bff' },
  { name: 'Mint', material: 'PLA', left: 120, color: '#5fe0b0' },
  { name: 'Carbon Grey', material: 'PA-CF', left: 611, color: '#55575c' },
  { name: 'Lipstick Red', material: 'ASA', left: 487, color: '#e0314b' },
  { name: 'Natural', material: 'TPU 95A', left: 260, color: '#e9e3d3' },
  { name: 'Lemon', material: 'PETG', left: 833, color: '#f3d33b' },
  { name: 'Violet', material: 'PLA Silk', left: 540, color: '#9966ff' },
]

const materials = [
  'PLA', 'PETG', 'ASA', 'ABS', 'TPU', 'PA-CF', 'PC', 'PVB', 'HIPS', 'PLA-CF',
  'PETG-CF', 'PP', 'PVA', 'Custom filament types',
]

const works = [
  { name: 'PrusaLink', kind: 'printers', dot: 'blue' },
  { name: 'Prusa Connect Local', kind: 'printers', dot: 'blue' },
  { name: 'OpenPrintTag', kind: 'NFC tags', dot: 'violet' },
  { name: 'ESP32 scales', kind: 'weighing', dot: 'green' },
  { name: 'Bluetooth scales', kind: 'weighing', dot: 'green' },
  { name: 'OpenID Connect', kind: 'sign-in', dot: 'amber' },
]
</script>

<style scoped>
.statement { padding-top: 120px; }

.statement-text {
  max-width: 980px;
  margin: 0 auto;
  text-align: center;
  font-size: clamp(26px, 3.2vw, 42px);
  font-weight: 500;
  letter-spacing: -0.03em;
  line-height: 1.15;
}
.statement-text .dim { color: #5f5f5f; }

.spools, .materials {
  overflow: hidden;
  mask-image: linear-gradient(90deg, transparent, #000 8%, #000 92%, transparent);
  -webkit-mask-image: linear-gradient(90deg, transparent, #000 8%, #000 92%, transparent);
}
.spools { margin-top: 88px; padding: 8px 0; }

.track {
  display: flex;
  gap: 14px;
  width: max-content;
  animation: marquee 60s linear infinite;
}
.track.slow { animation-duration: 90s; animation-direction: reverse; gap: 0; }

.spool {
  position: relative;
  display: flex;
  align-items: center;
  gap: 12px;
  width: 228px;
  padding: 14px 14px 18px;
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: 8px;
}
.spool-name { font-size: 14px; font-weight: 500; }
.spool-meta { font-size: 11px; color: var(--text-3); margin-top: 2px; }
.spool-bar {
  position: absolute;
  left: 14px;
  right: 14px;
  bottom: 8px;
  height: 2px;
  background: var(--line);
  border-radius: 1px;
  overflow: hidden;
}
.spool-bar span { display: block; height: 100%; opacity: 0.8; }

.materials { padding: 26px 0; }
.materials span {
  font-size: 20px;
  color: var(--text-2);
  padding: 0 22px;
  position: relative;
}
.materials span::after {
  content: '•';
  position: absolute;
  right: -4px;
  color: var(--text-3);
  font-size: 12px;
  top: 6px;
}

.works {
  display: grid;
  grid-template-columns: 200px 1fr;
  border-top: 1px solid var(--line-soft);
  padding-top: 0;
  padding-bottom: 0;
}
.works-label {
  font-size: 11px;
  color: var(--text-3);
  text-transform: uppercase;
  letter-spacing: 0.08em;
  padding: 26px 24px 26px 0;
  border-right: 1px solid var(--line-soft);
  display: flex;
  align-items: center;
}
.works-list {
  list-style: none;
  display: grid;
  grid-template-columns: repeat(6, 1fr);
}
.works-list li {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 18px 16px;
  border-right: 1px solid var(--line-soft);
  cursor: default;
}
.works-text { display: flex; flex-direction: column; gap: 2px; }
.works-name { font-size: 13px; color: var(--text-2); }
.works-kind { font-size: 10px; color: var(--text-3); }
.works-list li:last-child { border-right: 0; }

@keyframes marquee {
  from { transform: translateX(0); }
  to { transform: translateX(-50%); }
}

@media (max-width: 1000px) {
  .works { grid-template-columns: 1fr; }
  .works-label { border-right: 0; padding-bottom: 6px; }
  .works-list { grid-template-columns: repeat(3, 1fr); }
  .works-list li { padding: 14px 10px; border-bottom: 1px solid var(--line-soft); }
}
</style>
