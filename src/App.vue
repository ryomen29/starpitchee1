<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'
import MetricCard from './components/MetricCard.vue'
import AudiencePanel from './components/AudiencePanel.vue'
import { metrics, engagement, socials } from './data'

const contentSamples = [
  { title: 'Live mic performance', views: '3.5M', image: 'https://i1.ytimg.com/vi/d2lzNafRnA4/hqdefault.jpg', url: 'https://www.youtube.com/watch?v=d2lzNafRnA4' },
  { title: 'Official music moment', views: '1.9M', image: 'https://i2.ytimg.com/vi/90L4_s13wks/hqdefault.jpg', url: 'https://www.youtube.com/watch?v=90L4_s13wks' },
  { title: 'Live mic performance', views: '578K', image: 'https://i3.ytimg.com/vi/SNJ9jHeVKWU/hqdefault.jpg', url: 'https://www.youtube.com/watch?v=SNJ9jHeVKWU' }
]

const heroVisual = ref(null)
let revealObserver

function onImageError(event) {
  event.currentTarget.classList.add('image-failed')
  const fallback = event.currentTarget.nextElementSibling
  if (fallback) fallback.classList.add('fallback-visible')
}

function handleHeroPointer(event) {
  if (!heroVisual.value || window.matchMedia('(prefers-reduced-motion: reduce)').matches) return
  const rect = heroVisual.value.getBoundingClientRect()
  const x = (event.clientX - rect.left) / rect.width - 0.5
  const y = (event.clientY - rect.top) / rect.height - 0.5
  heroVisual.value.style.setProperty('--pointer-x', `${x * 8}px`)
  heroVisual.value.style.setProperty('--pointer-y', `${y * 8}px`)
}

function resetHeroPointer() {
  if (!heroVisual.value) return
  heroVisual.value.style.setProperty('--pointer-x', '0px')
  heroVisual.value.style.setProperty('--pointer-y', '0px')
}

onMounted(() => {
  revealObserver = new IntersectionObserver((entries, observer) => {
    entries.forEach((entry) => {
      if (!entry.isIntersecting) return
      entry.target.classList.add('is-visible')
      observer.unobserve(entry.target)
    })
  }, { threshold: 0.14, rootMargin: '0px 0px -8% 0px' })

  document.querySelectorAll('[data-reveal]').forEach((element) => revealObserver.observe(element))
})

onBeforeUnmount(() => revealObserver?.disconnect())
</script>

<template>
  <header class="site-header">
    <a class="wordmark" href="#top"><span>★</span> STARPITCHEE</a>
    <nav><a href="#numbers">INSIGHTS</a><a href="#content">CONTENT</a><a href="#partnerships">PARTNERSHIPS</a><a href="#contact">CONTACT</a></nav>
  </header>

  <main id="top">
    <section class="hero section-wrap" data-hero>
      <div class="hero-copy">
        <span class="eyebrow hero-eyebrow">OFFICIAL ELECTRONIC PRESS KIT · 2026</span>
        <h1><span class="hero-i-am">I AM</span><em>STAR STAR.</em></h1>
        <p class="hero-lede">Big personality. Wild humor. <strong>Unfiltered star power.</strong></p>
        <p class="hero-bio">Starpitchee brings an expressive, comedy-led presence to social media, creating memorable moments for an audience that comes for the personality and stays for the entertainment.</p>
        <a class="button" href="#contact"><span>LET’S COLLABORATE</span><b>↗</b></a>
      </div>
      <div ref="heroVisual" class="hero-visual" @pointermove="handleHeroPointer" @pointerleave="resetHeroPointer">
        <span class="hero-orbit" aria-hidden="true">★</span>
        <div class="portrait-frame">
          <img src="https://i1.ytimg.com/vi/d2lzNafRnA4/maxresdefault.jpg" alt="Starpitchee live microphone performance" @error="onImageError">
          <div class="image-placeholder hero-placeholder"><span>★</span><b>STAR PITCHEE</b><small>OFFICIAL ARTIST MEDIA</small></div>
        </div>
        <span class="vertical-note">CREATOR · COMEDY · MUSIC · ENTERTAINMENT</span>
      </div>
    </section>

    <div class="ticker" aria-label="Starpitchee brand statement"><span>COMEDY ✳ CULTURE ✳ MUSIC ✳ ENTERTAINMENT ✳ STAR POWER ✳ COMEDY ✳ CULTURE ✳ MUSIC ✳ ENTERTAINMENT ✳</span></div>

    <section id="about" class="about section-wrap" data-reveal>
      <div class="about-heading" data-reveal>
        <span class="eyebrow">01 / THE CREATOR</span>
        <h2>MADE TO<br><em>ENTERTAIN.</em></h2>
      </div>
      <div class="about-photo" data-reveal>
        <img src="https://i3.ytimg.com/vi/zyafM_9GypE/maxresdefault.jpg" alt="Starpitchee live performance" @error="onImageError">
        <div class="image-placeholder"><span>★</span><b>STAR PITCHEE</b><small>OFFICIAL ARTIST MEDIA</small></div>
      </div>
      <p class="about-copy" data-reveal>Meet <strong>STAR PITCHEE</strong>, also known as <b>“I AM STAR STAR.”</b> A bold, high-energy comedy creator whose personality leads the content. His platform presence creates opportunities for brands to show up in a playful, creator-led way.</p>
    </section>

    <section id="numbers" class="analytics-section section-wrap" data-reveal>
      <div class="section-heading" data-reveal>
        <div><span class="eyebrow">02 / CREATOR INTELLIGENCE</span><h2>Audience performance</h2><p>Platform-reported metrics from supplied creator screenshots.</p></div>
        <span class="source-status">● CREATOR DATA</span>
      </div>
      <div class="metric-grid">
        <MetricCard v-for="(item, index) in metrics" :key="item.platform" v-bind="item" :style="{ '--card-delay': `${index * 140}ms` }" />
      </div>
      <div class="analytics-grid">
        <article class="panel" data-reveal>
          <span class="eyebrow">ENGAGEMENT & GROWTH</span><h3>Platform snapshot</h3>
          <div class="data-table">
            <div v-for="item in engagement" :key="item[0]" class="data-row"><span>{{ item[0] }}</span><b>{{ item[1] }}</b></div>
          </div>
        </article>
        <AudiencePanel />
      </div>
      <p class="data-disclaimer">Data source: screenshots supplied for this project. Facebook is a 28-day snapshot; exact dates were not visible. Instagram period: Nov 16–Dec 15. TikTok LIVE period: Nov 17–Dec 14. Instagram dashboard views may include Facebook distribution; platform views are not combined. Verify all figures before public release.</p>
    </section>

    <section id="content" class="content-section section-wrap" data-reveal>
      <span class="eyebrow">03 / SELECTED CONTENT</span><h2>THE STAR EFFECT.</h2>
      <p class="section-intro">A snapshot of standout content performance and official artist moments.</p>
      <div class="content-grid">
        <a v-for="(item, index) in contentSamples" :key="item.url" class="content-card" :href="item.url" target="_blank" rel="noreferrer" :style="{ '--card-delay': `${index * 150}ms` }">
          <div class="content-image">
            <img :src="item.image" :alt="item.title" @error="onImageError">
            <div class="image-placeholder"><span>▶</span><small>OFFICIAL STAR PITCHEE MEDIA</small></div>
          </div>
          <div class="content-meta"><span>{{ item.title }}</span><b>{{ item.views }} <small>VIEWS</small></b></div>
        </a>
      </div>
      <p class="data-disclaimer">Featured view counts transcribed from supplied screenshots. Cards link to the creator’s platform profile until direct post URLs are supplied.</p>
    </section>

    <section id="partnerships" class="partnership-section section-wrap" data-reveal>
      <span class="eyebrow">04 / BRAND PARTNERSHIPS</span><h2>LET’S MAKE<br><em>SOME NOISE.</em></h2>
      <p class="section-intro">Bring your brand into Star Star’s world with personality-led creative collaborations.</p>
      <div class="offer-grid">
        <div v-for="(offer, index) in ['Sponsored short-form videos', 'Comedy-led product integrations', 'Social campaign content', 'Live activations & appearances']" :key="offer" :style="{ '--card-delay': `${index * 140}ms` }"><b>{{ String(index + 1).padStart(2, '0') }}</b><span>{{ offer }}</span><i>↗</i></div>
      </div>
      <small class="data-disclaimer">Proposed collaboration formats, subject to talent and management approval.</small>
    </section>

    <section id="contact" class="contact-section section-wrap" data-reveal>
      <div><span class="eyebrow">05 / BUSINESS INQUIRIES</span><h2>WORK WITH<br><em>STAR PITCHEE.</em></h2><p>For sponsorships, campaigns and creative partnerships.</p></div>
      <div class="contact-links"><a v-for="item in socials" :key="item.label" :href="item.url" target="_blank" rel="noreferrer">{{ item.label }} <span>↗</span></a><p class="data-disclaimer">Official management email to be added once confirmed.</p></div>
    </section>
  </main>
  <footer data-reveal><span>★ STARPITCHEE · I AM STAR STAR</span><span>ELECTRONIC PRESS KIT · 2026</span></footer>
</template>
