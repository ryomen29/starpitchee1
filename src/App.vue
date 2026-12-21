<script setup>
import { nextTick, onBeforeUnmount, onMounted, ref } from 'vue'
import MetricCard from './components/MetricCard.vue'
import AudiencePanel from './components/AudiencePanel.vue'
import { metrics, engagement, socials, profileStats } from './data'
import heroPhoto from '../img/starpitchee.jpeg'
import artistPortrait from '../img/sp.png'

const heroVisual = ref(null)
const mobileMenuOpen = ref(false)
const partnershipType = ref('')
const formErrors = ref({})
const formStatus = ref('')
const activeTikTokPlayer = ref(null)
const activeVideoPlayer = ref(null)
const aboutTikTokIframe = ref(null)
const aboutTikTokLoaded = ref(false)
const showTikTokInvitation = ref(false)
const heroArtistImage = heroPhoto
const aboutVideoCover = 'https://p16-common-sign.tiktokcdn.com/tos-useast8-p-0068-tx2/oMDUcEeAFIo25FkEAVCfbsQuLvwoBRAXaqIqAE~tplv-tiktokx-origin.image?dr=14575&x-expires=1797865200&x-signature=gB7kAzTeGHgXv472Cy08cP%2FYPLc%3D&t=4d5b0474&ps=13740610&shp=81f88b70&shcp=43f4a2f9&idc=my2'
const featuredTrack = {
  title: 'For a Long Time',
  artist: 'Star Pitchee',
  cover: 'https://image-cdn-fa.spotifycdn.com/image/ab67616d00001e0227c2fb47175ddbacf1f6a1d8',
  spotify: 'https://open.spotify.com/track/4YSo1h1dr062gmgqBMprwg',
  youtube: 'https://www.youtube.com/shorts/gWtI4_yUrY4',
  description: 'One of Star Pitchee’s top Spotify picks, “For a Long Time” is a polished 4:43 release that puts his expressive voice and unmistakable artist identity front and center.'
}
const form = ref({
  name: '',
  company: '',
  email: '',
  type: '',
  message: ''
})

const contentSamples = [
  {
    title: 'Pinned comedy video',
    platform: 'TikTok',
    views: '3.5M',
    image: 'https://p16-common-sign.tiktokcdn.com/tos-useast5-p-0068-tx/44c71ebcd626421ab31428f5c63b5013_1687996446~tplv-tiktokx-origin.image?dr=14575&x-expires=1797861600&x-signature=QH5V7GWIAW1RMgaKSoilwwaToEs%3D&t=4d5b0474&ps=13740610&shp=81f88b70&shcp=43f4a2f9&idc=my2',
    player: 'https://www.tiktok.com/player/v1/7249889464758062379?embed_from=oembed&music_info=1&description=1&autoplay=0',
    videoId: '7249889464758062379',
    url: 'https://www.tiktok.com/@starpitchee/video/7249889464758062379'
  },
  {
    title: 'Second pinned video',
    platform: 'TikTok',
    views: '1.9M',
    image: 'https://p16-common-sign.tiktokcdn.com/tos-useast5-p-0068-tx/5fc74fe35f4b4ee6a42b5db0f02868a8_1661376070~tplv-tiktokx-origin.image?dr=14575&x-expires=1797861600&x-signature=ZjNM3xKAHMBM4XYlz5bQ8YUWGZ4%3D&t=4d5b0474&ps=13740610&shp=81f88b70&shcp=43f4a2f9&idc=my2',
    player: 'https://www.tiktok.com/player/v1/7135555842987822379?embed_from=oembed&music_info=1&description=1&autoplay=0',
    videoId: '7135555842987822379',
    url: 'https://www.tiktok.com/@starpitchee/video/7135555842987822379'
  },
  {
    title: 'I Feel Like Teddy P',
    platform: 'TikTok',
    views: null,
    image: heroArtistImage,
    player: 'https://www.tiktok.com/player/v1/7718988861875014942?embed_from=oembed&music_info=1&description=1&autoplay=0',
    videoId: '7718988861875014942',
    url: 'https://www.tiktok.com/@starpitchee/video/7718988861875014942'
  },
  {
    title: 'Happy Thanksgiving For A Long Time',
    platform: 'Facebook',
    views: '578K',
    image: null,
    player: 'https://www.facebook.com/plugins/video.php?href=https%3A%2F%2Fwww.facebook.com%2Freel%2F1784919729720795&show_text=false&width=560',
    videoId: '1784919729720795',
    url: 'https://www.facebook.com/reel/1784919729720795'
  },
  {
    title: 'StarPitchee - “Feeling Myself” LIVE MIC PERFORMANCE',
    platform: 'YouTube',
    views: '6.8K',
    image: 'https://i1.ytimg.com/vi/d2lzNafRnA4/hqdefault.jpg',
    player: 'https://www.youtube-nocookie.com/embed/d2lzNafRnA4',
    videoId: 'd2lzNafRnA4',
    url: 'https://www.youtube.com/watch?v=d2lzNafRnA4'
  },
  {
    title: 'Starpitchee - Wagwan Wagwan',
    platform: 'YouTube',
    views: '9.8K',
    image: 'https://i2.ytimg.com/vi/90L4_s13wks/hqdefault.jpg',
    player: 'https://www.youtube-nocookie.com/embed/90L4_s13wks',
    videoId: '90L4_s13wks',
    url: 'https://www.youtube.com/watch?v=90L4_s13wks'
  },
  {
    title: 'Starpitchee - Thick & Thinning 2',
    platform: 'YouTube',
    views: '1.5K',
    image: 'https://i4.ytimg.com/vi/SNJ9jHeVKWU/hqdefault.jpg',
    player: 'https://www.youtube-nocookie.com/embed/SNJ9jHeVKWU',
    videoId: 'SNJ9jHeVKWU',
    url: 'https://www.youtube.com/watch?v=SNJ9jHeVKWU'
  },
  {
    title: 'Technical Difficulteez (Official Music Video)',
    platform: 'YouTube',
    views: '22,964',
    image: 'https://i.ytimg.com/vi/KSih-F_vBrs/hqdefault.jpg',
    player: 'https://www.youtube-nocookie.com/embed/KSih-F_vBrs',
    videoId: 'KSih-F_vBrs',
    url: 'https://www.youtube.com/watch?v=KSih-F_vBrs'
  }
]

const offers = [
  { name: 'Sponsorship', label: 'Sponsorships', type: 'Sponsorship' },
  { name: 'Brand partnership', label: 'Brand partnerships', type: 'Brand partnership' },
  { name: 'Product collaboration', label: 'Product collaborations', type: 'Product collaboration' },
  { name: 'Paid promotion', label: 'Paid promotions', type: 'Paid promotion' },
  { name: 'Event or appearance', label: 'Events and appearances', type: 'Event or appearance' },
  { name: 'Other', label: 'Other business inquiries', type: 'Other' }
]

const musicPlatforms = [
  { name: 'Spotify', url: 'https://open.spotify.com/artist/77bGnvwtUdvzBMyo2kqutl?si=cDz6u-U7TrOeFX8XhsPK2g', mark: 'S', color: '#1db954' },
  { name: 'YouTube', url: 'https://www.youtube.com/channel/UCylLb7Crsk-y_lKFLBePqFg', mark: '▶', color: '#ff0033' },
  { name: 'Apple Music', url: 'https://music.apple.com/us/artist/star-pitchee/1472699914', mark: 'A', color: '#fa2d48' },
  { name: 'SoundCloud', url: 'https://soundcloud.com/starstarforalongtime', mark: 'SC', color: '#ff5500' },
  { name: 'Pandora', url: 'https://pandora.com/artist/star-pitchee/ARdKVvtr7pdgX9', mark: 'P', color: '#3e82f7' },
  { name: 'Tidal', url: 'https://tidal.com/artist/star-pitchee/16259227', mark: 'T', color: '#111111' }
]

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

function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

function closeMobileMenu() {
  mobileMenuOpen.value = false
}

function playTikTok(videoId) {
  activeTikTokPlayer.value = videoId
}

function playVideo(videoId) {
  activeVideoPlayer.value = videoId
}

function playAboutTikTok() {
  showTikTokInvitation.value = false
  aboutTikTokLoaded.value = true
}

async function selectPartnership(type) {
  partnershipType.value = type
  form.value.type = type
  await nextTick()
  document.querySelector('#contact')?.scrollIntoView({ behavior: 'smooth', block: 'start' })
  document.querySelector('#partnership-type')?.focus({ preventScroll: true })
}

function validateForm() {
  const errors = {}
  if (!form.value.name.trim()) errors.name = 'Full name is required.'
  if (!form.value.company.trim()) errors.company = 'Company or brand name is required.'
  if (!form.value.email.trim()) errors.email = 'Email address is required.'
  else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.value.email)) errors.email = 'Enter a valid email address.'
  if (!form.value.type) errors.type = 'Select a partnership type.'
  if (!form.value.message.trim()) errors.message = 'Campaign details or a message is required.'
  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function submitInquiry() {
  formStatus.value = ''
  if (!validateForm()) {
    formStatus.value = 'Please correct the highlighted fields.'
    return
  }

  const subject = encodeURIComponent(`Starpitchee partnership inquiry — ${form.value.type}`)
  const body = encodeURIComponent(
    `Full name: ${form.value.name}\nCompany or brand: ${form.value.company}\nEmail: ${form.value.email}\nPartnership type: ${form.value.type}\n\nCampaign details:\n${form.value.message}`
  )
  const mailto = `mailto:starstarmgmt@gmail.com?subject=${subject}&body=${body}`
  formStatus.value = 'Your email application will be used to prepare this inquiry. Review and send the email there; no inquiry is submitted automatically by this website.'
  window.location.href = mailto
}

function handleTikTokPlayerMessage(event) {
  if (!event.data || event.data['x-tiktok-player'] !== true) return
  if (event.source !== aboutTikTokIframe.value?.contentWindow) return

  if (event.data.type === 'onStateChange' && event.data.value === 0) {
    showTikTokInvitation.value = true
  }
}

function dismissTikTokInvitation() {
  showTikTokInvitation.value = false
}

function openTikTokProfile() {
  window.open('https://www.tiktok.com/@starpitchee', '_blank', 'noopener,noreferrer')
  showTikTokInvitation.value = false
}

onMounted(() => {
  window.addEventListener('message', handleTikTokPlayerMessage)
  revealObserver = new IntersectionObserver((entries, observer) => {
    entries.forEach((entry) => {
      if (!entry.isIntersecting) return
      entry.target.classList.add('is-visible')
      observer.unobserve(entry.target)
    })
  }, { threshold: 0.03, rootMargin: '0px 0px -8% 0px' })

  document.querySelectorAll('[data-reveal]').forEach((element) => {
    const rect = element.getBoundingClientRect()
    if (rect.top < window.innerHeight && rect.bottom > 0) {
      element.classList.add('is-visible')
    } else {
      revealObserver.observe(element)
    }
  })
})

onBeforeUnmount(() => {
  window.removeEventListener('message', handleTikTokPlayerMessage)
  revealObserver?.disconnect()
})
</script>

<template>
  <header class="site-header">
    <a class="wordmark" href="#top"><span>★</span> STARPITCHEE</a>
    <button class="menu-toggle" type="button" :aria-expanded="mobileMenuOpen" aria-controls="primary-navigation" :aria-label="mobileMenuOpen ? 'Close navigation menu' : 'Open navigation menu'" @click="toggleMobileMenu">
      <span></span><span></span><span></span>
    </button>
    <nav id="primary-navigation" :class="{ 'is-open': mobileMenuOpen }" aria-label="Primary navigation">
      <a href="#about" @click="closeMobileMenu">ABOUT</a>
      <a href="#numbers" @click="closeMobileMenu">INSIGHTS</a>
      <a href="#content" @click="closeMobileMenu">CONTENT</a>
      <a href="#partnerships" @click="closeMobileMenu">PARTNERSHIPS</a>
      <a href="#contact" @click="closeMobileMenu">CONTACT</a>
    </nav>
  </header>

  <main id="top">
    <section class="hero section-wrap" data-hero>
      <span class="eyebrow hero-eyebrow">OFFICIAL ELECTRONIC PRESS KIT · 2026</span>
      <div ref="heroVisual" class="hero-visual hero-composition" @pointermove="handleHeroPointer" @pointerleave="resetHeroPointer">
        <div class="hero-artist-name" aria-label="Starpitchee">STARPITCHEE</div>
        <div class="hero-portrait">
          <img :src="artistPortrait" alt="Starpitchee black-and-white portrait" loading="eager" @error="onImageError">
          <div class="image-placeholder hero-placeholder"><span>★</span><b>STAR PITCHEE</b><small>OFFICIAL ARTIST MEDIA</small></div>
        </div>
        <div class="hero-slogan" aria-label="Made to entertain">
          <span>MADE TO</span>
          <b>ENTERTAIN</b>
        </div>
        <div class="hero-identity"><span>I AM STAR</span> <em>STAR</em></div>
      </div>
      <div class="hero-copy">
        <p class="hero-lede">Music. Comedy. <strong>Unfiltered personality.</strong></p>
        <p class="hero-bio">Starpitchee brings an expressive, high-energy presence to music and entertainment—creating memorable moments with comedy, performance and a distinctly original voice.</p>
        <a class="button" href="#contact"><span>LET’S COLLABORATE</span><b>↗</b></a>
      </div>
    </section>

    <div class="ticker" aria-label="Starpitchee brand statement"><span>COMEDY ✳ CULTURE ✳ MUSIC ✳ ENTERTAINMENT ✳ STAR POWER ✳ COMEDY ✳ CULTURE ✳ MUSIC ✳ ENTERTAINMENT ✳</span></div>

    <section id="about" class="about artist-epk section-wrap" data-reveal>
      <div class="about-section-heading" data-reveal>
        <span class="eyebrow">01 / THE ARTIST & CREATOR</span>
        <h2>ARTIST<br><em>PROFILE.</em></h2>
      </div>

      <div class="artist-profile-grid">
        <article class="artist-bio" data-reveal>
          <span class="eyebrow">ARTIST PROFILE</span>
          <p>Meet <strong>STAR PITCHEE</strong>, also known as <b>“I AM STAR STAR.”</b> A bold, high-energy music artist and entertainer whose comedy-led personality is the center of every memorable moment. His presence spans short-form video, live performance and official music releases.</p>
        </article>
        <article class="artist-highlights" data-reveal>
          <span class="eyebrow">CREATOR HIGHLIGHTS</span>
          <div class="highlight-grid">
            <div v-for="item in profileStats" :key="item.platform">
              <strong>{{ item.value }}</strong>
              <span>{{ item.platform }}</span>
              <small>{{ item.label }}</small>
            </div>
          </div>
        </article>
      </div>

      <div class="artist-media-grid">
        <article class="about-video" data-reveal>
          <iframe
            v-if="aboutTikTokLoaded"
            ref="aboutTikTokIframe"
            src="https://www.tiktok.com/player/v1/7699645519638940959?embed_from=oembed&music_info=1&description=1&autoplay=0&loop=0"
            title="Official Starpitchee TikTok video 7699645519638940959"
            loading="lazy"
            allow="autoplay; fullscreen; picture-in-picture"
            referrerpolicy="strict-origin-when-cross-origin"
          ></iframe>
          <button v-else type="button" class="about-video-thumbnail" aria-label="Play Starpitchee TikTok video 7699645519638940959" @click="playAboutTikTok">
            <img :src="aboutVideoCover" alt="Official cover for Starpitchee TikTok video 7699645519638940959" loading="eager" @error="onImageError">
            <span class="about-play-mark" aria-hidden="true">▶</span>
          </button>
          <div v-if="showTikTokInvitation" class="tiktok-invitation" role="dialog" aria-label="Follow Starpitchee on TikTok">
            <span class="invitation-eyebrow">ENJOYED THE SHOW?</span>
            <h3>Want to see more of Starpitchee?</h3>
            <div class="invitation-actions">
              <button type="button" class="invitation-primary" @click="openTikTokProfile">YES, TAKE ME TO TIKTOK ↗</button>
              <button type="button" class="invitation-secondary" @click="dismissTikTokInvitation">MAYBE LATER</button>
            </div>
          </div>
          <a href="https://www.tiktok.com/@starpitchee/video/7699645519638940959" target="_blank" rel="noreferrer">Watch on TikTok ↗</a>
        </article>

        <article class="featured-track" data-reveal>
          <span class="featured-track-label">FEATURED TRACK · SPOTIFY TOP PICK</span>
          <div class="featured-track-art">
            <img :src="featuredTrack.cover" :alt="`${featuredTrack.title} official cover artwork`" loading="lazy" @error="onImageError">
            <span aria-hidden="true">▶</span>
          </div>
          <div class="featured-track-copy">
            <span class="eyebrow">{{ featuredTrack.artist }}</span>
            <h3>{{ featuredTrack.title }}</h3>
            <p>{{ featuredTrack.description }}</p>
            <div class="featured-track-actions">
              <a :href="featuredTrack.spotify" target="_blank" rel="noreferrer">LISTEN ON SPOTIFY ↗</a>
              <a :href="featuredTrack.youtube" target="_blank" rel="noreferrer">YOUTUBE LIVE MIC ↗</a>
            </div>
          </div>
        </article>
      </div>
    </section>

    <section id="numbers" class="analytics-section section-wrap" data-reveal>
      <div class="section-heading" data-reveal>
        <div><span class="eyebrow">02 / CREATOR INTELLIGENCE</span><h2>Audience performance</h2><p>Platform-reported metrics from supplied creator data.</p></div>
        <span class="source-status">● AS OF DEC 19, 2026</span>
      </div>
      <div class="profile-stats" aria-label="Official social profiles as of December 19, 2026">
        <article v-for="item in profileStats" :key="item.platform">
          <span>{{ item.platform }}</span><strong>{{ item.value }}</strong><small>{{ item.label }}</small>
        </article>
      </div>
      <div class="metric-grid">
        <MetricCard v-for="(item, index) in metrics" :key="item.platform" v-bind="item" :style="{ '--card-delay': `${index * 140}ms` }" />
      </div>
      <div class="analytics-grid">
        <article class="panel" data-reveal>
          <span class="eyebrow">REPORTING-PERIOD ANALYTICS</span><h3>Platform snapshot</h3>
          <div class="data-table">
            <div v-for="item in engagement" :key="item[0]" class="data-row"><span>{{ item[0] }}</span><b>{{ item[1] }}</b></div>
          </div>
        </article>
        <AudiencePanel />
      </div>
      <p class="data-disclaimer">Lifetime YouTube figures are profile statistics, separate from historical report periods. Facebook: 28-day report. Instagram: Nov 16–Dec 15. TikTok LIVE: Nov 17–Dec 14. Platform views are not combined.</p>
    </section>

    <section class="partner-value section-wrap" data-reveal>
      <div class="partner-heading">
        <span class="eyebrow">03 / PARTNER WITH STAR STAR</span>
        <h2>Personality with reach.</h2>
        <p>Designed for brands that want entertainment-led storytelling, social relevance and a direct connection to a highly concentrated U.S. audience.</p>
      </div>
      <div class="partner-grid">
        <article><strong>201.5K</strong><span>Combined followers and subscribers</span><small>Facebook + Instagram + TikTok + YouTube; not unique people</small></article>
        <article><strong>96.1%</strong><span>U.S.-based Instagram audience</span><small>Instagram audience location</small></article>
        <article><strong>73.9%</strong><span>Male Instagram audience</span><small>Instagram gender distribution</small></article>
        <article><strong>81.7%</strong><span>Aged 25–44 on Instagram</span><small>Combined core age segment</small></article>
        <article><strong>3.5M</strong><span>Pinned TikTok comedy video</span><small>Supplied QA reference views</small></article>
        <article><strong>1.9M</strong><span>Second pinned TikTok video</span><small>Supplied QA reference views</small></article>
      </div>
    </section>

    <section id="content" class="content-section section-wrap" data-reveal>
      <span class="eyebrow">04 / SELECTED CONTENT</span><h2>THE STAR EFFECT.</h2>
      <p class="section-intro">Standout moments across TikTok, Facebook and YouTube.</p>
      <div class="content-grid">
        <article v-for="(item, index) in contentSamples" :key="item.url" class="content-card" :style="{ '--card-delay': `${index * 150}ms` }">
          <div class="content-image portrait-content" v-if="item.platform === 'TikTok'">
            <iframe
              v-if="activeTikTokPlayer === item.videoId"
              :src="item.player"
              :title="item.title"
              loading="lazy"
              allow="autoplay; fullscreen; picture-in-picture"
              referrerpolicy="strict-origin-when-cross-origin"
            ></iframe>
            <button v-else type="button" class="tiktok-thumbnail" :aria-label="`Play ${item.title} on TikTok`" @click="playTikTok(item.videoId)">
              <img :src="item.image" :alt="`${item.title} — Starpitchee TikTok video thumbnail`" loading="lazy" @error="onImageError">
              <div class="image-placeholder"><span>▶</span><small>OFFICIAL STAR PITCHEE MEDIA</small></div>
              <span class="play-mark">▶</span>
            </button>
            <span class="platform-badge">TikTok</span>
            <a class="embed-fallback" :href="item.url" target="_blank" rel="noreferrer">Open on TikTok ↗</a>
          </div>
          <div v-else class="content-image platform-content">
            <iframe
              v-if="activeVideoPlayer === item.videoId"
              :src="item.player"
              :title="item.title"
              loading="lazy"
              allow="autoplay; fullscreen; picture-in-picture"
              referrerpolicy="strict-origin-when-cross-origin"
            ></iframe>
            <button v-else type="button" class="platform-thumbnail" :aria-label="`Play ${item.title} on ${item.platform}`" @click="playVideo(item.videoId)">
              <img v-if="item.image" :src="item.image" :alt="`${item.title} — ${item.platform} thumbnail`" loading="lazy" @error="onImageError">
              <div v-else class="image-placeholder fallback-card"><span>▶</span><b>{{ item.title }}</b><small>FACEBOOK · OFFICIAL REEL LINK</small></div>
              <div v-if="item.image" class="image-placeholder"><span>▶</span><small>OFFICIAL STAR PITCHEE MEDIA</small></div>
              <span class="play-mark">▶</span>
            </button>
            <span class="platform-badge">{{ item.platform }}</span>
            <a class="embed-fallback" :href="item.url" target="_blank" rel="noreferrer">Open on {{ item.platform }} ↗</a>
          </div>
          <div class="content-meta"><span>{{ item.title }}</span><b v-if="item.views">{{ item.views }} <small>VIEWS</small></b></div>
        </article>
      </div>
      <p class="data-disclaimer">Reference view counts are retained as supplied: 578K for the Facebook Thanksgiving Reel. Facebook currently exposes 25K in live public metadata and its QA screenshot showed a different count; none of these figures is silently presented as a verified current count. YouTube page 1 reference counts are shown as supplied QA figures, while current channel RSS values may differ.</p>
    </section>

    <section class="music-section section-wrap" data-reveal>
      <div class="music-heading"><span class="eyebrow">05 / LISTEN</span><h2>Starpitchee,<br><em>in your rotation.</em></h2></div>
      <div class="platform-grid">
        <a v-for="platform in musicPlatforms" :key="platform.name" :href="platform.url" target="_blank" rel="noreferrer" :style="{ '--platform-color': platform.color }">
          <div class="platform-icon-stage" :class="`platform-${platform.name.toLowerCase().replace(' ', '-')}`">
            <svg v-if="platform.name === 'Spotify'" viewBox="0 0 64 64" aria-hidden="true"><circle cx="32" cy="32" r="30" fill="#1db954"/><path d="M15 24c12-4 27-3 39 2" fill="none" stroke="#fff" stroke-width="5" stroke-linecap="round"/><path d="M18 34c10-3 22-2 33 2" fill="none" stroke="#fff" stroke-width="4.5" stroke-linecap="round"/><path d="M21 43c8-2 17-1 27 2" fill="none" stroke="#fff" stroke-width="4" stroke-linecap="round"/></svg>
            <svg v-else-if="platform.name === 'YouTube'" viewBox="0 0 64 64" aria-hidden="true"><rect x="5" y="12" width="54" height="40" rx="12" fill="#ff0033"/><path d="M27 22l16 10-16 10z" fill="#fff"/></svg>
            <svg v-else-if="platform.name === 'Apple Music'" viewBox="0 0 64 64" aria-hidden="true"><rect x="2" y="2" width="60" height="60" rx="14" fill="url(#appleGradient)"/><defs><linearGradient id="appleGradient" x1="0" y1="0" x2="1" y2="1"><stop stop-color="#fa5c66"/><stop offset="1" stop-color="#fa233b"/></linearGradient></defs><path d="M40 15v29.5c0 5.2-4.6 8.5-9.5 7.2-4.2-1.1-6.7-4.9-5.6-8.4 1.1-3.6 5.3-5.5 9.1-4.2V23l12-2.8v19.6c0 5.1-4.4 8.4-9.3 7.2-4.2-1-6.6-4.8-5.6-8.3 1.1-3.5 5.1-5.4 8.9-4.3V19z" fill="#fff"/><path d="M42 12c-1 4-4 7-8 7 1-4 3.7-7 8-7z" fill="#fff"/></svg>
            <svg v-else-if="platform.name === 'SoundCloud'" viewBox="0 0 64 64" aria-hidden="true"><rect x="2" y="2" width="60" height="60" rx="14" fill="#ff5500"/><path d="M12 39h7v-9h-7zm9 2h7V27h-7zm9-1h18c5 0 8-3 8-7 0-5-4-8-9-8-1-7-7-12-14-12-7 0-12 5-13 12v15z" fill="#fff"/><circle cx="48" cy="27" r="5" fill="#fff"/></svg>
            <svg v-else-if="platform.name === 'Pandora'" viewBox="0 0 64 64" aria-hidden="true"><circle cx="32" cy="32" r="30" fill="#3e82f7"/><path d="M21 15h14c11 0 18 6 18 16s-7 17-18 17H21zm9 8v17h5c6 0 9-3 9-9 0-5-3-8-9-8z" fill="#fff"/></svg>
            <svg v-else-if="platform.name === 'Tidal'" viewBox="0 0 64 64" aria-hidden="true"><circle cx="32" cy="32" r="30" fill="#111"/><path d="M32 10l8 8-8 8-8-8zm-16 16l8 8-8 8-8-8zm16 0l8 8-8 8-8-8zm16 0l8 8-8 8-8-8z" fill="#fff"/></svg>
          </div>
          <span class="platform-mark" :style="{ background: platform.color }" aria-hidden="true"></span>
          <b>{{ platform.name }}</b>
          <i>Listen now ↗</i>
        </a>
      </div>
    </section>

    <section id="partnerships" class="partnership-section section-wrap" data-reveal>
      <span class="eyebrow">06 / BRAND PARTNERSHIPS</span><h2>LET’S MAKE<br><em>SOME NOISE.</em></h2>
      <p class="section-intro">Bring your brand into Star Star’s world with personality-led creative collaborations.</p>
      <div class="offer-grid">
        <button v-for="(offer, index) in offers" :key="offer.name" type="button" :style="{ '--card-delay': `${index * 140}ms` }" @click="selectPartnership(offer.type)">
          <b>{{ String(index + 1).padStart(2, '0') }}</b><span>{{ offer.label }}</span><i>↗</i>
        </button>
      </div>
      <a class="email-link" href="mailto:starstarmgmt@gmail.com">starstarmgmt@gmail.com <b>↗</b></a>
    </section>

    <section id="contact" class="contact-section section-wrap" data-reveal>
      <div class="contact-copy">
        <span class="eyebrow">07 / BUSINESS INQUIRIES</span>
        <h2>LET’S<br><em>COLLABORATE.</em></h2>
        <p>For sponsorships, bookings, brand partnerships, collaborations and general business inquiries.</p>
        <a class="direct-email" href="mailto:starstarmgmt@gmail.com">starstarmgmt@gmail.com ↗</a>
      </div>
      <form class="inquiry-form" novalidate @submit.prevent="submitInquiry">
        <div class="form-row">
          <label>Full name<input v-model="form.name" type="text" autocomplete="name" :aria-invalid="!!formErrors.name"></label>
          <small v-if="formErrors.name" class="field-error">{{ formErrors.name }}</small>
        </div>
        <div class="form-row">
          <label>Company or brand name<input v-model="form.company" type="text" autocomplete="organization" :aria-invalid="!!formErrors.company"></label>
          <small v-if="formErrors.company" class="field-error">{{ formErrors.company }}</small>
        </div>
        <div class="form-row">
          <label>Email address<input v-model="form.email" type="email" autocomplete="email" :aria-invalid="!!formErrors.email"></label>
          <small v-if="formErrors.email" class="field-error">{{ formErrors.email }}</small>
        </div>
        <div class="form-row">
          <label>Partnership type
            <select id="partnership-type" v-model="form.type" :aria-invalid="!!formErrors.type">
              <option value="">Select a type</option>
              <option>Sponsorship</option><option>Brand partnership</option><option>Product collaboration</option>
              <option>Paid promotion</option><option>Event or appearance</option><option>Other</option>
            </select>
          </label>
          <small v-if="formErrors.type" class="field-error">{{ formErrors.type }}</small>
        </div>
        <div class="form-row">
          <label>Campaign details or message<textarea v-model="form.message" rows="5" :aria-invalid="!!formErrors.message"></textarea></label>
          <small v-if="formErrors.message" class="field-error">{{ formErrors.message }}</small>
        </div>
        <button class="submit-button" type="submit"><span>PREPARE EMAIL INQUIRY</span><b>↗</b></button>
        <p class="form-status" role="status">{{ formStatus }}</p>
      </form>
    </section>
  </main>

  <footer data-reveal>
    <div class="footer-socials">
      <a v-for="item in socials" :key="item.label" :href="item.url" target="_blank" rel="noreferrer">{{ item.label }} ↗</a>
    </div>
    <a href="mailto:starstarmgmt@gmail.com">starstarmgmt@gmail.com</a>
    <span>★ STARPITCHEE · I AM STAR STAR · EPK 2026</span>
  </footer>
</template>
