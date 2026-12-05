<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

// Data Fetching
const { data: b } = await useFetch('/api/info.json', { default: () => null })

// Normalization Helpers
const clean = (val: unknown) => (typeof val === 'string' ? val.trim() : '')
const safeArr = <T>(val: unknown) => (Array.isArray(val) ? (val as T[]) : [])
const safeNum = (val: unknown) => {
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

const businessName = computed(() => clean(b.value?.title) || 'Beauty Hut')
const categories = computed(() => safeArr<string>(b.value?.categories))
const rating = computed(() => safeNum(b.value?.review_rating) || 0)
const reviewCount = computed(() => safeNum(b.value?.review_count) || 0)

// SEO & Schema
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: `${businessName.value} | Beauty Salon in Islamabad`,
})

useSeoMeta({
  title: `${businessName.value} | Beauty Salon in Islamabad`,
  description: `Visit ${businessName.value} in Islamabad for expert beauty services including facials, hair styling, nails, and spa treatments. Rated ${rating.value}/5 by our community.`,
  ogTitle: `${businessName.value} | Beauty Salon in Islamabad`,
  ogDescription: `Professional beauty and spa services at ${businessName.value}. Book your relaxing experience today.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

// Mobile Menu
const isMenuOpen = ref(false)

// Contact Form
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via the website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh flex flex-col font-sans text-stone-900 bg-white [--brand:#d97757] [--brand-dark:#b95e41] [--brand-soft:#fef2ef] [--brand-ink:#8a442e]">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-stone-100">
      <nav class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <div class="font-bold text-xl tracking-tight">{{ businessName }}</div>
        
        <!-- Desktop Nav -->
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about">About</a>
          <a href="#services">Services</a>
          <a href="#reviews">Reviews</a>
          <a href="#contact">Contact</a>
        </div>
        
        <UButton to="tel:+923468560773" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
        <button class="md:hidden" @click="isMenuOpen = !isMenuOpen" aria-label="Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <!-- Mobile Menu -->
    <div v-if="isMenuOpen" class="fixed inset-0 z-40 bg-white pt-20 px-4 md:hidden">
      <div class="flex flex-col gap-6 text-lg font-medium" @click="isMenuOpen = false">
        <a href="#about">About</a>
        <a href="#services">Services</a>
        <a href="#reviews">Reviews</a>
        <a href="#contact">Contact</a>
      </div>
    </div>

    <main id="skip" class="flex-grow">
      <!-- Hero -->
      <section class="max-w-7xl mx-auto px-4 py-16 md:py-24 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <UBadge variant="subtle" class="mb-4 bg-(--brand-soft) text-(--brand-ink)">{{ b?.category || 'Beauty Services' }}</UBadge>
          <h1 class="text-5xl md:text-6xl font-extrabold tracking-tighter mb-6 text-pretty">{{ businessName }}</h1>
          <p class="text-lg text-stone-600 mb-8 max-w-lg">Professional beauty, spa, and wellness services located in Islamabad. Experience relaxation and personalized care in our expert-led clinic.</p>
          <div class="flex gap-4">
            <UButton size="lg" to="#contact" class="bg-(--brand) hover:bg-(--brand-dark)">Book Appointment</UButton>
            <UButton size="lg" variant="outline" to="tel:+923468560773">Call to Book</UButton>
          </div>
        </div>
        <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLeUOeSyVQKGej6nkGhgQx8yj-jiFJJqm9CG2OyVAq_osJibsZbv6Mgdc61xbrpg5qIX4MheRO0sA2lYfFlQbs5iS4aWCYLE2Usa6Smn8d8WN0AIx_NGPR64Pp1hsyvnRQBa6paDrA=w408-h544-k-no" 
             class="rounded-2xl shadow-xl w-full aspect-square object-cover" alt="Interior view" loading="eager" fetchpriority="high" />
      </section>

      <!-- Services -->
      <section id="services" class="max-w-7xl mx-auto px-4 py-20 bg-stone-50 rounded-3xl">
        <h2 class="text-3xl font-bold mb-12 text-center">Our Services</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="cat in categories.slice(0, 6)" :key="cat" class="bg-white p-6 rounded-xl border border-stone-100 shadow-sm">
            <UIcon name="i-lucide-check-circle-2" class="size-8 text-(--brand) mb-4" />
            <h3 class="font-bold text-lg mb-2">{{ cat }}</h3>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="max-w-7xl mx-auto px-4 py-20">
        <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews ({{ reviewCount }})</h2>
        <div class="grid md:grid-cols-2 gap-8">
          <div v-for="review in safeArr(b?.user_reviews).slice(0, 4)" :key="review.review_id" class="p-6 border rounded-xl shadow-xs">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
              <div>
                <div class="font-bold">{{ review.Name }}</div>
                <div class="text-sm text-stone-500">{{ review.Rating }} Stars</div>
              </div>
            </div>
            <p class="text-stone-700 line-clamp-4">{{ review.Description }}</p>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="max-w-7xl mx-auto px-4 py-20 grid md:grid-cols-2 gap-16">
        <div>
          <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
          <p class="mb-8">Located at {{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}. Contact us to learn more or book your services.</p>
          <div class="flex flex-col gap-4">
            <a :href="'tel:' + b?.phone" class="flex items-center gap-3 text-(--brand-ink) font-medium"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</a>
            <div class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.address }}</div>
          </div>
        </div>
        <form @submit.prevent="submitForm" class="bg-white p-8 border rounded-2xl shadow-sm">
          <div class="grid gap-4">
            <input v-model="form.name" required placeholder="Name" class="p-3 border rounded-lg" />
            <input v-model="form.email" required type="email" placeholder="Email" class="p-3 border rounded-lg" />
            <textarea v-model="form.message" required placeholder="Message" class="p-3 border rounded-lg h-32"></textarea>
            <input v-model="form.website" tabindex="-1" class="hidden" aria-hidden="true" />
            <UButton type="submit" size="lg" :disabled="status === 'sending'" class="bg-(--brand)">Send via Email</UButton>
            <p v-if="status === 'success'" class="text-sm text-green-600">Your email app should have opened.</p>
          </div>
        </form>
      </section>
    </main>

    <footer class="border-t py-12 text-center text-sm text-stone-500">
      &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 bg-white border-t flex pb-[env(safe-area-inset-bottom)]">
      <UButton to="tel:+923468560773" class="flex-1 rounded-none bg-(--brand)">Call</UButton>
      <UButton to="#contact" class="flex-1 rounded-none bg-stone-900">Message</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
