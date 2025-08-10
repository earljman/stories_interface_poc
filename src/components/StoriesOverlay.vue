<template>
  <teleport to="body">
    <div v-if="open" class="overlay" @click.self="onClose">
      <div class="story-container">
        <header class="progress">
          <div
            v-for="(s, i) in items"
            :key="i"
            class="bar"
          >
            <span
              class="fill"
              :style="{ width: i < index ? '100%' : i === index ? progressPct + '%' : '0%' }"
            />
          </div>
          <button class="close" @click="onClose" aria-label="Close">✕</button>
        </header>

        <div class="viewport">
          <button class="tap left" @click="prev" aria-label="Previous" />
          <button class="tap right" @click="next" aria-label="Next" />

          <img v-if="current?.type === 'image'" :src="current?.src" :alt="current?.alt || 'Story'" />
          <video
            v-else-if="current?.type === 'video'"
            ref="videoRef"
            :src="current?.src"
            playsinline
            webkit-playsinline
            preload="auto"
            :muted="true"
            :autoplay="true"
          />
        </div>
      </div>
    </div>
  </teleport>
</template>

<script setup>
import { defineProps, defineEmits, ref, watch, computed, onMounted, onBeforeUnmount } from 'vue'

const props = defineProps({
  open: { type: Boolean, default: false },
  startIndex: { type: Number, default: 0 },
  items: {
    type: Array,
    required: true,
    // [{ type: 'image'|'video', src: string, alt?: string, durationMs?: number }]
  },
})

const emit = defineEmits(['close'])

const index = ref(props.startIndex)
const progressPct = ref(0)
const timerId = ref(null)
const videoRef = ref(null)

const current = computed(() => props.items[index.value])

function onClose() {
  stop()
  emit('close')
}

function next() {
  if (index.value < props.items.length - 1) {
    index.value++
  } else {
    onClose()
  }
}

function prev() {
  if (index.value > 0) {
    index.value--
  }
}

function stop() {
  if (timerId.value) {
    cancelAnimationFrame(timerId.value)
    timerId.value = null
  }
  progressPct.value = 0
  if (videoRef.value) {
    videoRef.value.pause()
    videoRef.value.currentTime = 0
  }
}

function play() {
  stop()
  const item = current.value
  if (!item) return

  if (item.type === 'video') {
    // Drive progress by video duration
    const video = videoRef.value
    const onEnded = () => next()
    video.removeEventListener?.('ended', onEnded)
    video.addEventListener('ended', onEnded)
    video.currentTime = 0
    video.play().catch(() => {})
    const step = () => {
      if (!video.duration || video.paused) {
        timerId.value = requestAnimationFrame(step)
        return
      }
      progressPct.value = Math.min(100, (video.currentTime / video.duration) * 100)
      timerId.value = requestAnimationFrame(step)
    }
    timerId.value = requestAnimationFrame(step)
    return
  }

  // Image: use durationMs fallback
  const durationMs = item.durationMs ?? 3000
  const started = performance.now()
  const loop = (now) => {
    const elapsed = now - started
    progressPct.value = Math.min(100, (elapsed / durationMs) * 100)
    if (elapsed >= durationMs) {
      next()
      return
    }
    timerId.value = requestAnimationFrame(loop)
  }
  timerId.value = requestAnimationFrame(loop)
}

watch(() => props.open, (isOpen) => {
  if (isOpen) {
    index.value = props.startIndex
    // Delay play to next tick for video ref binding
    requestAnimationFrame(() => play())
  } else {
    stop()
  }
})

watch(index, () => {
  requestAnimationFrame(() => play())
})

function onKeydown(e) {
  if (!props.open) return
  if (e.key === 'ArrowRight') next()
  if (e.key === 'ArrowLeft') prev()
  if (e.key === 'Escape') onClose()
}

onMounted(() => window.addEventListener('keydown', onKeydown))
onBeforeUnmount(() => window.removeEventListener('keydown', onKeydown))
</script>

<style scoped>
.overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.9);
  display: grid;
  place-items: center;
  z-index: 50;
}
.story-container {
  position: relative;
  width: min(420px, 100vw);
  height: min(90vh, 800px);
  aspect-ratio: 9 / 16;
  background: #0b0b0f;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 10px 40px rgba(0,0,0,0.4);
}
.progress {
  position: absolute;
  top: 8px;
  left: 10px;
  right: 10px;
  display: flex;
  gap: 6px;
  z-index: 2;
}
.bar {
  flex: 1;
  height: 4px;
  background: rgba(255,255,255,0.25);
  border-radius: 999px;
  overflow: hidden;
}
.bar .fill {
  display: block;
  height: 100%;
  background: white;
  width: 0%;
  transition: width 0.1s linear;
}
.close {
  position: absolute;
  right: 0;
  top: -2px;
  background: none;
  border: none;
  color: white;
  font-size: 18px;
  padding: 8px 12px;
  cursor: pointer;
}
.viewport {
  position: absolute;
  inset: 0;
  display: grid;
  place-items: center;
}
.viewport img, .viewport video {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.tap {
  position: absolute;
  top: 0;
  bottom: 0;
  width: 48%;
  background: transparent;
  border: none;
}
.tap.left { left: 0; }
.tap.right { right: 0; }
</style>


