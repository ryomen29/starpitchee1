<script setup>
import { ageDistribution } from '../data'
</script>
<template>
  <article class="panel audience-panel">
    <div class="panel-heading">
      <div><span class="eyebrow">AUDIENCE PROFILE</span><h3>Who’s watching</h3></div>
      <span class="period">Instagram · Nov 16–Dec 15</span>
    </div>
    <div class="audience-summary">
      <div class="donut"><div><strong>96.1%</strong><small>United States</small></div></div>
      <div class="audience-stats">
        <div><strong>81.7%</strong><span>Aged 25–44</span></div>
        <div><strong>73.9%</strong><span>Men</span></div>
        <div><strong>26.1%</strong><span>Women</span></div>
      </div>
    </div>
    <h4>Age distribution</h4>
    <div v-for="item in ageDistribution" :key="item.label" class="age-row">
      <span>{{ item.label }}</span><div class="track"><i :style="{ width: item.value + '%' }"></i></div><b>{{ item.value }}%</b>
    </div>
    <p class="muted footnote">Audience insights reporting period ending Dec 15. Percentages are shown as supplied.</p>
  </article>
</template>
