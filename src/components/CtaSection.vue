<template>
  <section id="get-started" class="band cta" aria-labelledby="cta-title">
    <div class="cta-dots halftone" aria-hidden="true"></div>
    <div class="cta-inner pad">
      <h2 id="cta-title" class="display cta-title">
        Start tracking<br />
        <span class="blue">with SpoolSync.</span>
      </h2>
      <p class="cta-sub">
        GPL-3.0 licensed and free to run on your own hardware. The getting started
        guide goes from an empty server to your first tracked spool.
      </p>
      <div class="cta-actions">
        <a :href="GET_STARTED" class="btn btn-light">Get started</a>
        <a :href="DOCS" class="btn btn-line">Read the docs</a>
      </div>
    </div>
  </section>
</template>

<script setup>
import { DOCS, GET_STARTED } from '../links.js'
</script>

<style scoped>
.cta { position: relative; overflow: hidden; padding: 140px 0 150px; text-align: center; }

.cta-dots {
  mask-image: radial-gradient(ellipse 34% 46% at 56% 44%, #000 0%, transparent 70%);
  -webkit-mask-image: radial-gradient(ellipse 34% 46% at 56% 44%, #000 0%, transparent 70%);
  opacity: 0.6;
}

.cta-inner { position: relative; }

.cta-title { font-size: clamp(44px, 7vw, 92px); }

.cta-sub {
  max-width: 470px;
  margin: 28px auto 0;
  color: var(--text-2);
  font-size: 16px;
  line-height: 1.6;
}

.cta-actions { display: flex; justify-content: center; gap: 10px; margin-top: 34px; flex-wrap: wrap; }
</style>
