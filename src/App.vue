<template>
  <a href="#main-content" class="skip-link">Skip to main content</a>
  <NavBar />
  <div class="frame">
    <main id="main-content" tabindex="-1">
      <HeroSection />
      <StatementSection />
      <FeaturesSection />
      <ResourcesSection />
      <InstallSection />
      <CtaSection />
    </main>
    <FooterSection />
  </div>
</template>

<script setup>
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import StatementSection from './components/StatementSection.vue'
import FeaturesSection from './components/FeaturesSection.vue'
import ResourcesSection from './components/ResourcesSection.vue'
import InstallSection from './components/InstallSection.vue'
import CtaSection from './components/CtaSection.vue'
import FooterSection from './components/FooterSection.vue'
</script>

<style>
.skip-link {
  position: absolute;
  left: -999px;
  top: auto;
  z-index: 9999;
  background: #fff;
  color: #0a0a0a;
  padding: 8px 16px;
  border-radius: 6px;
}
.skip-link:focus { left: 16px; top: 16px; outline: 2px solid var(--blue); }
main:focus { outline: none; }
</style>
