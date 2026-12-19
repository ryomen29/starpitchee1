<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'

defineProps({ platform: String, value: String, label: String, period: String, note: String })

const card = ref(null)
const displayValue = ref('')
let observer
let animationFrame

onMounted(() => {
  const valueElement = card.value?.querySelector('[data-metric-value]')
  if (!valueElement) return
  observer = new IntersectionObserver(([entry]) => {
    if (!entry.isIntersecting) return
    observer.disconnect()
    const original = valueElement.dataset.value
    const suffix = original.endsWith('M') ? 'M' : original.endsWith('K') ? 'K' : original.includes(',') ? '' : ''
    const decimalMatch = original.match(/^[0-9]+(?:\.([0-9]+))?/)
    const decimals = decimalMatch?.[1]?.length || 0
    const target = Number(original.replace(/[^0-9.]/g, ''))
    const duration = 1800
    const start = performance.now()

    const tick = (now) => {
      const progress = Math.min((now - start) / duration, 1)
      const eased = 1 - Math.pow(1 - progress, 3)
      const current = target * eased
      displayValue.value = `${current.toFixed(original.includes('.') ? decimals : 0)}${suffix}`
      if (progress < 1) animationFrame = requestAnimationFrame(tick)
    }
    animationFrame = requestAnimationFrame(tick)
  }, { threshold: 0.35, rootMargin: '0px 0px -5% 0px' })
  observer.observe(card.value)
})

onBeforeUnmount(() => {
  observer?.disconnect()
  cancelAnimationFrame(animationFrame)
})
</script>
<template>
  <article ref="card" class="metric-card" :style="{ '--card-delay': $attrs.style?.['--card-delay'] }">
    <div class="metric-head"><span>{{ platform }}</span><span class="arrow">↗</span></div>
    <strong data-metric-value :data-value="value">{{ displayValue || '0' + (value.endsWith('M') ? 'M' : value.endsWith('K') ? 'K' : '') }}</strong>
    <p>{{ label }}</p>
    <small>{{ period }}</small>
    <div class="metric-note">{{ note }}</div>
  </article>
</template>
