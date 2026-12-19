<script setup lang="ts">
import { onMounted, ref } from 'vue'

const status = ref('加载中...')

async function loadHealth() {
  status.value = '加载中...'
  try {
    const res = await fetch('/api/health')
    if (!res.ok) throw new Error(`HTTP ${res.status}`)
    status.value = JSON.stringify(await res.json(), null, 2)
  } catch (e) {
    status.value = '请求失败：' + (e as Error).message
  }
}

onMounted(loadHealth)
</script>

<template>
  <main style="padding: 24px; font-family: system-ui, sans-serif">
    <h1>墨练 · 系统状态</h1>
    <pre>{{ status }}</pre>
    <button @click="loadHealth">重新检查</button>
  </main>
</template>
