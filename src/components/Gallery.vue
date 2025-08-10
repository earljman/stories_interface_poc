<template>
  <div class="gallery">
    <button
      v-for="(item, idx) in items"
      :key="idx"
      class="tile"
      @click="$emit('open', idx)"
    >
      <img v-if="item.type === 'image'" :src="item.src" :alt="item.alt || 'Image'" loading="lazy" />
      <div v-else class="video-thumb">
        <video :src="item.src" muted playsinline preload="metadata"></video>
        <span class="badge">▶</span>
      </div>
    </button>
  </div>
</template>

<script setup>
import { defineProps } from 'vue'

defineProps({
  items: {
    type: Array,
    required: true,
    // [{ type: 'image'|'video', src: string, alt?: string }]
  },
})
</script>

<style scoped>
.gallery {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
}
.tile {
  position: relative;
  aspect-ratio: 1 / 1;
  border: none;
  padding: 0;
  border-radius: 10px;
  overflow: hidden;
  background: #111318;
  cursor: pointer;
}
img, video {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}
.video-thumb .badge {
  position: absolute;
  right: 6px;
  bottom: 6px;
  background: rgba(0,0,0,0.6);
  color: white;
  border-radius: 999px;
  padding: 2px 6px;
  font-size: 12px;
}
</style>


