<script setup>
import { ref } from 'vue'
import LinkMenu from './components/LinkMenu.vue'
import Gallery from './components/Gallery.vue'
import StoriesOverlay from './components/StoriesOverlay.vue'

const links = [
  { label: 'Follow on Twitter', href: 'https://twitter.com', icon: '🐦' },
  { label: 'TikTok', href: 'https://tiktok.com', icon: '🎵' },
  { label: 'Instagram', href: 'https://instagram.com', icon: '📸' },
  { label: 'YouTube', href: 'https://youtube.com', icon: '▶️' },
]

const items = [
  { type: 'image', src: 'https://images.unsplash.com/photo-1526404801291-168f91bffb3c?auto=format&fit=crop&w=900&q=60', alt: 'City', durationMs: 2500 },
  { type: 'image', src: 'https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=900&q=60', alt: 'Forest', durationMs: 3000 },
  { type: 'video', src: 'https://cdn.coverr.co/videos/coverr-a-woman-on-a-bridge-2322/1080p.mp4', alt: 'Bridge' },
  { type: 'image', src: 'https://images.unsplash.com/photo-1501785888041-af3ef285b470?auto=format&fit=crop&w=900&q=60', alt: 'Mountains', durationMs: 2500 },
  { type: 'image', src: 'https://images.unsplash.com/photo-1469474968028-56623f02e42e?auto=format&fit=crop&w=900&q=60', alt: 'Lake', durationMs: 2500 },
  { type: 'video', src: 'https://cdn.coverr.co/videos/coverr-traveling-by-train-2542/1080p.mp4', alt: 'Train' },
]

const overlayOpen = ref(false)
const startIndex = ref(0)

function openOverlay(idx) {
  startIndex.value = idx
  overlayOpen.value = true
}

function closeOverlay() {
  overlayOpen.value = false
}
</script>

<template>
  <main class="container">
    <section class="profile">
      <img src="/vite.svg" alt="Avatar" class="avatar" />
      <h1>My Links</h1>
      <p class="bio">Creator • Photographer • Traveler</p>
      <LinkMenu :links="links" />
    </section>

    <section class="grid">
      <Gallery :items="items" @open="openOverlay" />
    </section>
  </main>

  <StoriesOverlay :open="overlayOpen" :start-index="startIndex" :items="items" @close="closeOverlay" />
</template>

<style scoped>
.container {
  min-height: 100dvh;
  display: grid;
  grid-template-columns: 280px 1fr;
  gap: 24px;
  padding: 24px;
}
.profile {
  position: sticky;
  top: 16px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.avatar {
  width: 64px;
  height: 64px;
  border-radius: 12px;
}
.bio { opacity: 0.8; }

.grid { align-self: start; }

@media (max-width: 800px) {
  .container {
    display: flex;
    flex-direction: column;
  }
}
</style>
