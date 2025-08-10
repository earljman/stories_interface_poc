<template>
  <nav class="link-menu">
    <ul>
      <li v-for="link in links" :key="link.href">
        <a :href="link.href" target="_blank" rel="noopener noreferrer">
          <span class="emoji" v-if="link.icon">{{ link.icon }}</span>
          <span class="label">{{ link.label }}</span>
        </a>
      </li>
    </ul>
  </nav>
  
</template>

<script setup>
import { defineProps } from 'vue'

defineProps({
  links: {
    type: Array,
    required: true,
    // [{ label: string, href: string, icon?: string }]
  },
})
</script>

<style scoped>
.link-menu {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.link-menu ul {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.link-menu a {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 16px;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.06);
  color: white;
  text-decoration: none;
  backdrop-filter: blur(4px);
  transition: transform 0.15s ease, background 0.2s ease;
}
.link-menu a:hover {
  transform: translateY(-1px);
  background: rgba(255, 255, 255, 0.10);
}
.emoji {
  font-size: 18px;
}
.label {
  font-weight: 600;
  letter-spacing: 0.2px;
}
</style>


