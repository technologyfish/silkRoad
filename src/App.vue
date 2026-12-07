<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import Home from './pages/Home.vue'
import Performance from './pages/Performance.vue'
import PerformanceDetail from './pages/PerformanceDetail.vue'
import Listen from './pages/Listen.vue'
import ListenDetail from './pages/ListenDetail.vue'
import Voice from './pages/Voice.vue'
import Engagement from './pages/Engagement.vue'
import Contact from './pages/Contact.vue'
import PdfPreview from './pages/PdfPreview.vue'

const currentRoute = ref(window.location.hash || '#/')

function resolveView(hash) {
  if (hash === '#/performance') return Performance
  if (hash.startsWith('#/performance-detail')) return PerformanceDetail
  if (hash === '#/listen') return Listen
  if (hash.startsWith('#/listen-detail')) return ListenDetail
  if (hash.startsWith('#/pdf-preview')) return PdfPreview
  if (hash === '#/voice') return Voice
  if (hash === '#/engagement') return Engagement
  if (hash === '#/contact') return Contact
  return Home
}

const currentView = ref(resolveView(currentRoute.value))

function onHashChange() {
  currentRoute.value = window.location.hash || '#/'
  currentView.value = resolveView(currentRoute.value)
}

onMounted(() => {
  window.addEventListener('hashchange', onHashChange)
})

onBeforeUnmount(() => {
  window.removeEventListener('hashchange', onHashChange)
})
</script>

<template>
  <div id="app">
    <component :is="currentView" />
  </div>
</template>

<style lang="scss">
@import './assets/scss/_var.scss';
@import './assets/scss/_common.scss';

body {
  margin: 0;
  font-family: Georgia, 'Times New Roman', serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  background-color: $color-background-light;
}

#app {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}
</style>