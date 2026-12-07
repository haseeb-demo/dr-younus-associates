`<script setup lang="ts">
/**
 * Dr Younus & Associates - Professional Dental Landing Page
 * Created with Nuxt 4, Tailwind v4, and Nuxt UI.
 * 
 * Features:
 * - Dynamic data fetching from /api/info.json
 * - Defensive programming for all business data fields
 * - Production-ready SEO and Schema.org (Dentist)
 * - Accessibility-first components (WAI-ARIA)
 * - Mailto-based contact form with honeypot protection
 * - Mobile action bar for quick conversions
 */

import { ref, computed, onMounted } from 'vue'

// --- Data Fetching ---

const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business data
const b = computed(() => liveData.value || {
  title: "Dr Younus & Associates",
  category: "Dentist",
  address: "Karachi, Pakistan",
  phone: "+92 340 6495050",
  review_rating: 4.6,
  review_count: 18,
  complete_address: { city: "Karachi", country: "PK" }
})

// --- Helpers ---

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

// --- SEO & Metadata ---

const pageTitle = computed(() => {
  const name = cleanString(b.value?.title) || 'Dr Younus & Associates'
  const cat = cleanString(b.value?.category) || 'Dentist'
  const city = cleanString(b.value?.complete_address?.city) || 'Karachi'
  return `${name} | ${cat} in ${city}`
})

const pageDesc = computed(() => {
  const name = b.value?.title || 'Dr Younus & Associates'
  const rating = b.value?.review_rating ? `Rated ${b.value.review_rating}/5. ` : ''
  return `${name} provides professional dental care in Karachi. ${rating}Specializing in dental treatments with a focus on hygiene and patient satisfaction.`
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image Declarations
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: b.value?.title || 'Dr Younus & Associates',
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || b.value?.address,
      addressLocality: b.value?.complete_address?.city || 'Karachi',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    telephone: b.value?.phone,
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count,
    priceRange: '$$'
  })
])

// --- State Management ---

const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// --- Logic ---

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

const galleryImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  safeArray(b.value?.images).forEach(img => {
    if (typeof img === 'string') imgs.push(img)
  })
  return Array.from(new Set(imgs)).slice(0, 9)
})

const accessibilityOptions = computed(() => {
  const about = safeArray(b.value?.about)
  const acc = about.find(a => a?.id === 'accessibility')
  return safeArray(acc?.options).filter(o => o?.enabled).map(o => o.name)
})

const reviews = computed(() => {
  const list = safeArray(b.value?.user_reviews)
  return list.filter(r => r?.Description || r?.text_original).slice(0, 6)
})

const mapsUrl = computed(() => {
  if (b.value?.latitude && b.value?.longitude) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_WITH_REAL_KEY_OR_USE_IFRAME_FALLBACK&q=${b.value.latitude},${b.value.longitude}`
  }
  const addr = b.value?.address ? encodeURIComponent(b.value.address) : ''
  return addr ? `https://www.google.com/maps?q=${addr}&output=embed` : ''
})

const externalMapsLink = computed(() => {
  if (b.value?.link) return b.value.link
  const addr = b.value?.address ? encodeURIComponent(b.value.address) : ''
  return `https://www.google.com/maps/search/?api=1&query=${addr}`
})

// --- Form Handler ---

async function handleContactSubmit() {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }

  // Basic validation
  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\n` +
    `Email: ${contactForm.value.email}\n` +
    `Phone: ${contactForm.value.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.value.message}`
  )

  const emailRecipient = b.value?.emails?.[0] || 'info@dryounus.example.com'
  const mailtoUrl = `mailto:${emailRecipient}?subject=${subject}&body=${body}`

  // Wait a beat for visual feedback
  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }, 600)
}

definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div 
    class="min-h-screen bg-white font-sans text-slate-900 selection:bg-(--brand-soft) selection:text-(--brand-ink)"
    style="--brand: #0ea5e9; --brand-dark: #0284c7; --brand-soft: #f0f9ff; --brand-ink: #075985;"
  >
    <!-- Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-lg focus:outline-2 focus:outline-(--brand)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <div class="flex size-10 items-center justify-center rounded-lg bg-(--brand) text-white shadow-sm">
            <UIcon name="i-lucide-stethoscope" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900 sm:text-2xl">
            {{ b?.title || 'Dr Younus & Associates' }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden items-center gap-8 md:flex">
          <a 
            v-for="link in navLinks" 
            :key="link.href" 
            :href="link.href"
            class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)"
          >
            {{ link.name }}
          </a>
          <UButton 
            :to="`tel:${b?.phone}`" 
            color="sky" 
            variant="solid" 
            class="bg-(--brand) hover:bg-(--brand-dark) transition-transform active:scale-95"
            label="Call Clinic"
          />
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="flex size-10 items-center justify-center rounded-md text-slate-600 hover:bg-slate-50 md:hidden"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Nav -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="-translate-y-4 opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="-translate-y-4 opacity-0"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-16 z-50 border-b border-slate-100 bg-white p-4 shadow-xl md:hidden">
          <nav class="flex flex-col gap-4">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href"
              @click="isMenuOpen = false"
              class="block rounded-lg px-4 py-3 text-base font-semibold text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
            >
              {{ link.name }}
            </a>
            <div class="mt-2 border-t border-slate-100 pt-4">
              <UButton 
                block 
                size="lg" 
                :to="`tel:${b?.phone}`"
                color="sky"
                class="bg-(--brand)"
                label="Call Now"
                icon="i-lucide-phone"
              />
            </div>
          </nav>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:items-center lg:gap-12">
            <div class="lg:col-span-7">
              <div class="inline-flex items-center gap-2 rounded-full bg-(--brand-soft) px-3 py-1 text-sm font-semibold text-(--brand-ink) mb-6">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                {{ b?.complete_address?.city || 'Karachi' }}
              </div>
              <h1 class="text-4xl font-extrabold tracking-tight text-slate-900 sm:text-5xl lg:text-6xl text-pretty">
                {{ b?.title || 'Expert Dental Care' }}
              </h1>
              <p class="mt-6 max-w-2xl text-lg leading-relaxed text-slate-600 text-balance">
                Professional specialists providing quality dental treatments in a safe, hygienic, and friendly environment. We comfort you before we treat you.
              </p>
              
              <div class="mt-10 flex flex-wrap gap-4">
                <UButton 
                  size="xl" 
                  to="#contact" 
                  class="bg-(--brand) hover:bg-(--brand-dark) px-8"
                  label="Book Appointment"
                />
                <UButton 
                  size="xl" 
                  variant="outline" 
                  color="gray" 
                  to="#services"
                  class="px-8"
                  label="Explore Services"
                />
              </div>

              <div v-if="b?.review_rating" class="mt-12 flex items-center gap-6">
                <div class="flex items-center gap-1">
                  <UIcon 
                    v-for="i in 5" 
                    :key="i" 
                    name="i-lucide-star" 
                    class="size-5"
                    :class="i <= Math.floor(b.review_rating) ? 'fill-amber-400 text-amber-400' : 'text-slate-300'"
                  />
                </div>
                <div class="text-sm text-slate-500">
                  <span class="font-bold text-slate-900">{{ b.review_rating }} / 5</span>
                  from {{ b.review_count }} verified reviews
                </div>
              </div>
            </div>
            
            <div class="mt-16 lg:col-span-5 lg:mt-0">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-square overflow-hidden rounded-3xl bg-slate-100 shadow-2xl transition-transform hover:scale-[1.02] duration-500">
                  <img 
                    v-if="b?.thumbnail"
                    :src="b.thumbnail" 
                    :alt="b.title"
                    class="h-full w-full object-cover"
                    referrerpolicy="no-referrer"
                    decoding="async"
                    fetchpriority="high"
                  />
                  <div v-else class="flex h-full w-full items-center justify-center bg-linear-to-br from-(--brand) to-(--brand-dark)">
                    <UIcon name="i-lucide-smile" class="size-32 text-white/20" />
                  </div>
                </div>
                <!-- Floating Card -->
                <div class="absolute -bottom-6 -left-6 hidden rounded-2xl bg-white p-6 shadow-xl sm:block">
                  <div class="flex items-center gap-4">
                    <div class="flex size-12 items-center justify-center rounded-full bg-emerald-100 text-emerald-600">
                      <UIcon name="i-lucide-check-circle" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-slate-900">Walk-ins Accepted</p>
                      <p class="text-xs text-slate-500">Professional Staff Available</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Features -->
      <section class="bg-slate-50 py-16 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <div class="mx-auto flex size-12 items-center justify-center rounded-xl bg-white shadow-sm mb-4">
                <UIcon name="i-lucide-sparkles" class="size-6 text-(--brand)" />
              </div>
              <h3 class="text-sm font-bold text-slate-900">Hygienic Care</h3>
              <p class="mt-1 text-xs text-slate-500">Clean & sterile environment</p>
            </div>
            <div class="text-center">
              <div class="mx-auto flex size-12 items-center justify-center rounded-xl bg-white shadow-sm mb-4">
                <UIcon name="i-lucide-heart" class="size-6 text-(--brand)" />
              </div>
              <h3 class="text-sm font-bold text-slate-900">Friendly Team</h3>
              <p class="mt-1 text-xs text-slate-500">Patient comfort first</p>
            </div>
            <div class="text-center">
              <div class="mx-auto flex size-12 items-center justify-center rounded-xl bg-white shadow-sm mb-4">
                <UIcon name="i-lucide-wallet" class="size-6 text-(--brand)" />
              </div>
              <h3 class="text-sm font-bold text-slate-900">Budget Friendly</h3>
              <p class="mt-1 text-xs text-slate-500">Affordable quality treatment</p>
            </div>
            <div class="text-center">
              <div class="mx-auto flex size-12 items-center justify-center rounded-xl bg-white shadow-sm mb-4">
                <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
              </div>
              <h3 class="text-sm font-bold text-slate-900">Convenient Hours</h3>
              <p class="mt-1 text-xs text-slate-500">Available 6 days a week</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-24 scroll-mt-24 overflow-hidden">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="md:grid md:grid-cols-2 md:items-center md:gap-16">
            <div class="relative">
              <div class="absolute -top-4 -left-4 size-24 rounded-full bg-(--brand-soft) blur-3xl"></div>
              <div class="relative space-y-6">
                <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">About Our Practice</h2>
                <div class="prose prose-slate max-w-none text-slate-600">
                  <p>
                    Located in the heart of Karachi at Tipu Sultan Road, Dr Younus & Associates is dedicated to providing comprehensive dental care that prioritizes patient satisfaction and comfort.
                  </p>
                  <p>
                    Our clinic is recognized by patients for its clean environment and highly cooperative management. We understand that dental care can be a concern for many, which is why we focus on creating a stress-free experience from the moment you walk through our doors.
                  </p>
                </div>
                
                <div v-if="accessibilityOptions.length > 0" class="mt-8">
                  <h3 class="text-sm font-bold uppercase tracking-wider text-slate-400 mb-4">Accessibility</h3>
                  <div class="flex flex-wrap gap-2">
                    <UBadge 
                      v-for="opt in accessibilityOptions" 
                      :key="opt"
                      variant="soft"
                      color="blue"
                      class="rounded-full"
                    >
                      {{ opt }}
                    </UBadge>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="mt-12 md:mt-0">
              <div class="rounded-2xl border border-slate-100 bg-slate-50 p-8 shadow-sm">
                <h3 class="text-xl font-bold text-slate-900 mb-6">Patient Feedback Highlights</h3>
                <ul class="space-y-4">
                  <li class="flex items-start gap-4">
                    <div class="mt-1 rounded-full bg-emerald-100 p-1 text-emerald-600">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <p class="text-slate-600 text-sm">"Very clean environment and friendly doctors who comfort you before treatment."</p>
                  </li>
                  <li class="flex items-start gap-4">
                    <div class="mt-1 rounded-full bg-emerald-100 p-1 text-emerald-600">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <p class="text-slate-600 text-sm">"Quality service at affordable charges with patient satisfaction as priority."</p>
                  </li>
                  <li class="flex items-start gap-4">
                    <div class="mt-1 rounded-full bg-emerald-100 p-1 text-emerald-600">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <p class="text-slate-600 text-sm">"Accepts walk-ins and provides expert specialized treatments."</p>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="bg-slate-900 py-24 text-white scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 text-center mb-16">
          <h2 class="text-3xl font-bold tracking-tight sm:text-4xl">Our Specializations</h2>
          <p class="mt-4 text-slate-400">Comprehensive dental solutions for your entire family.</p>
        </div>
        
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div 
              v-for="service in [
                { title: 'General Dentistry', desc: 'Routine check-ups, cleanings, and preventative care to keep your smile healthy.', icon: 'i-lucide-shield-check' },
                { title: 'Specialist Consultations', desc: 'Expert advice and treatment from specialized dental professionals.', icon: 'i-lucide-graduation-cap' },
                { title: 'Cosmetic Procedures', desc: 'Enhance your smile with modern aesthetic dental solutions.', icon: 'i-lucide-sparkles' },
                { title: 'Oral Hygiene', desc: 'Professional cleaning and hygiene education for long-term health.', icon: 'i-lucide-droplets' },
                { title: 'Restorative Care', desc: 'Fillings, crowns, and bridges to restore functionality and comfort.', icon: 'i-lucide-hammer' },
                { title: 'Emergency Treatment', desc: 'Compassionate care for urgent dental issues and pain relief.', icon: 'i-lucide-ambulance' }
              ]"
              :key="service.title"
              class="group relative rounded-2xl bg-slate-800 p-8 transition-all hover:-translate-y-1 hover:bg-slate-800/50"
            >
              <div class="flex size-12 items-center justify-center rounded-xl bg-(--brand) mb-6 transition-transform group-hover:scale-110">
                <UIcon :name="service.icon" class="size-6 text-white" />
              </div>
              <h3 class="text-xl font-bold mb-3">{{ service.title }}</h3>
              <p class="text-slate-400 text-sm leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery (Optional) -->
      <section v-if="galleryImages.length >= 3" class="py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-center mb-16">Clinic Gallery</h2>
          <div class="grid grid-cols-2 gap-4 md:grid-cols-3">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx"
              class="aspect-square overflow-hidden rounded-xl bg-slate-100"
            >
              <img 
                :src="img" 
                alt="Clinic Interior"
                class="h-full w-full object-cover transition-transform hover:scale-105 duration-700"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="bg-slate-50 py-24 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col items-center justify-between gap-8 mb-16 md:flex-row md:items-end">
            <div class="text-center md:text-left">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Patient Stories</h2>
              <p class="mt-4 text-slate-600">See what our patients say about their experience with us.</p>
            </div>
            <div v-if="b?.review_rating" class="flex flex-col items-center gap-2 rounded-2xl bg-white p-6 shadow-sm">
              <span class="text-4xl font-extrabold text-slate-900">{{ b.review_rating }}</span>
              <div class="flex gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
              </div>
              <span class="text-xs font-bold text-slate-400 uppercase tracking-widest">Average Rating</span>
            </div>
          </div>

          <div class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
            <article 
              v-for="review in reviews" 
              :key="review.review_id"
              class="flex flex-col justify-between rounded-2xl bg-white p-8 shadow-xs border border-slate-100"
            >
              <div>
                <div class="flex items-center gap-1 mb-4 text-amber-400">
                  <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <blockquote class="text-slate-600 italic text-sm leading-relaxed mb-6">
                  "{{ review.Description || review.text_original }}"
                </blockquote>
              </div>
              <div class="flex items-center gap-3 border-t border-slate-50 pt-4">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="sm"
                  class="bg-slate-100"
                />
                <div>
                  <div class="text-sm font-bold text-slate-900">{{ review.Name || 'Verified Patient' }}</div>
                  <div class="text-xs text-slate-400">{{ review.When }}</div>
                </div>
              </div>
            </article>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2">
            <!-- Opening Hours -->
            <div>
              <h2 class="text-3xl font-bold mb-8">Opening Hours</h2>
              <div class="divide-y divide-slate-100 rounded-2xl border border-slate-100 overflow-hidden">
                <div 
                  v-for="(hours, day) in b?.open_hours" 
                  :key="day"
                  class="flex items-center justify-between p-4 transition-colors"
                  :class="todayDay === day ? 'bg-(--brand-soft) text-(--brand-ink)' : 'bg-white'"
                >
                  <span class="font-bold">{{ day }}</span>
                  <div class="flex flex-col items-end">
                    <span 
                      v-for="h in safeArray(hours)" 
                      :key="h" 
                      class="text-sm"
                      :class="h === 'Closed' ? 'text-rose-500 font-medium' : ''"
                    >
                      {{ h }}
                    </span>
                    <span v-if="todayDay === day" class="text-[10px] uppercase tracking-tighter font-bold">Today</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map & Contact Info -->
            <div class="space-y-8">
              <h2 class="text-3xl font-bold">Find Us</h2>
              <div class="rounded-2xl bg-slate-100 overflow-hidden shadow-inner h-[300px] relative">
                <iframe 
                  v-if="mapsUrl"
                  :src="mapsUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  class="grayscale hover:grayscale-0 transition-all duration-500"
                ></iframe>
                <div v-else class="flex h-full items-center justify-center bg-slate-200">
                  <UIcon name="i-lucide-map-pin" class="size-12 text-slate-400" />
                </div>
              </div>
              <div class="grid gap-4 sm:grid-cols-2">
                <a 
                  :href="externalMapsLink" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="flex items-center gap-4 rounded-xl border border-slate-100 p-4 transition-all hover:border-(--brand) hover:bg-(--brand-soft) group"
                >
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-slate-50 group-hover:bg-white text-slate-400 group-hover:text-(--brand)">
                    <UIcon name="i-lucide-navigation" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-bold uppercase text-slate-400">Address</div>
                    <div class="text-sm font-medium line-clamp-2">{{ b?.address || 'View on Maps' }}</div>
                  </div>
                </a>
                <a 
                  :href="`tel:${b?.phone}`"
                  class="flex items-center gap-4 rounded-xl border border-slate-100 p-4 transition-all hover:border-(--brand) hover:bg-(--brand-soft) group"
                >
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-slate-50 group-hover:bg-white text-slate-400 group-hover:text-(--brand)">
                    <UIcon name="i-lucide-phone-call" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-bold uppercase text-slate-400">Phone</div>
                    <div class="text-sm font-medium">{{ b?.phone || 'Call us' }}</div>
                  </div>
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form -->
      <section id="contact" class="bg-slate-900 py-24 text-white scroll-mt-24">
        <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12">
            <h2 class="text-3xl font-bold">Contact Our Management</h2>
            <p class="mt-4 text-slate-400">Have a question? Send us an enquiry and our team will get back to you.</p>
          </div>

          <form @submit.prevent="handleContactSubmit" class="space-y-6">
            <!-- Honeypot -->
            <div class="hidden" aria-hidden="true">
              <input v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
            </div>

            <div class="grid gap-6 sm:grid-cols-2">
              <div class="space-y-2">
                <label for="name" class="text-sm font-bold text-slate-300">Name *</label>
                <input 
                  id="name" 
                  v-model="contactForm.name"
                  type="text" 
                  required 
                  maxlength="100"
                  placeholder="Your full name"
                  class="w-full rounded-lg bg-slate-800 border-transparent px-4 py-3 text-white focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden transition-all"
                  :aria-invalid="formStatus === 'error' && !contactForm.name"
                />
              </div>
              <div class="space-y-2">
                <label for="email" class="text-sm font-bold text-slate-300">Email *</label>
                <input 
                  id="email" 
                  v-model="contactForm.email"
                  type="email" 
                  required 
                  maxlength="254"
                  placeholder="your@email.com"
                  class="w-full rounded-lg bg-slate-800 border-transparent px-4 py-3 text-white focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden transition-all"
                />
              </div>
            </div>

            <div class="space-y-2">
              <label for="phone" class="text-sm font-bold text-slate-300">Phone (Optional)</label>
              <input 
                id="phone" 
                v-model="contactForm.phone"
                type="tel" 
                maxlength="30"
                placeholder="Your phone number"
                class="w-full rounded-lg bg-slate-800 border-transparent px-4 py-3 text-white focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden transition-all"
              />
            </div>

            <div class="space-y-2">
              <label for="message" class="text-sm font-bold text-slate-300">Message *</label>
              <textarea 
                id="message" 
                v-model="contactForm.message"
                required 
                rows="4" 
                maxlength="2000"
                placeholder="How can we help you today?"
                class="w-full rounded-lg bg-slate-800 border-transparent px-4 py-3 text-white focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden transition-all"
              ></textarea>
            </div>

            <div class="flex flex-col items-center gap-4">
              <UButton 
                type="submit" 
                size="xl" 
                block 
                :loading="formStatus === 'sending'"
                class="bg-(--brand) hover:bg-(--brand-dark) h-14 text-lg font-bold"
                label="Prepare Email Enquiry"
                icon="i-lucide-mail"
              />
              <p class="text-xs text-slate-500 text-center">
                This form will open your email application to send the message.
              </p>
            </div>

            <div 
              v-if="formStatus === 'success'" 
              class="rounded-lg bg-emerald-950/30 border border-emerald-800 p-4 text-emerald-400 text-center"
              aria-live="polite"
            >
              Your email application should have opened. If it didn't, please contact us at {{ b?.emails?.[0] || '+92 340 6495050' }}.
            </div>
            <div 
              v-if="formStatus === 'error'" 
              class="rounded-lg bg-rose-950/30 border border-rose-800 p-4 text-rose-400 text-center"
              aria-live="polite"
            >
              Please fill in all required fields accurately.
            </div>
          </form>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 pt-16 pb-24 lg:pb-16 border-t border-slate-100">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 sm:grid-cols-2 lg:grid-cols-4">
          <div>
            <div class="flex items-center gap-2 mb-6">
              <div class="flex size-8 items-center justify-center rounded-lg bg-(--brand) text-white">
                <UIcon name="i-lucide-stethoscope" class="size-5" />
              </div>
              <span class="text-lg font-bold tracking-tight text-slate-900">{{ b?.title }}</span>
            </div>
            <p class="text-sm text-slate-500 leading-relaxed">
              Providing specialist dental care with a focus on patient satisfaction and clinical excellence in Karachi.
            </p>
          </div>
          
          <div>
            <h4 class="text-sm font-bold text-slate-900 uppercase tracking-widest mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-sm text-slate-500 hover:text-(--brand-ink)">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-sm font-bold text-slate-900 uppercase tracking-widest mb-6">Location</h4>
            <p class="text-sm text-slate-500 mb-4">{{ b?.address }}</p>
            <UButton 
              :to="externalMapsLink" 
              target="_blank"
              variant="link" 
              color="sky" 
              label="Get Directions" 
              icon="i-lucide-external-link" 
              class="p-0"
            />
          </div>

          <div>
            <h4 class="text-sm font-bold text-slate-900 uppercase tracking-widest mb-6">Connect</h4>
            <div class="space-y-4">
              <a :href="`tel:${b?.phone}`" class="flex items-center gap-3 text-sm text-slate-500 hover:text-(--brand-ink)">
                <UIcon name="i-lucide-phone" class="size-4" />
                {{ b?.phone }}
              </a>
              <div v-if="b?.emails?.[0]" class="flex items-center gap-3 text-sm text-slate-500">
                <UIcon name="i-lucide-mail" class="size-4" />
                {{ b.emails[0] }}
              </div>
            </div>
          </div>
        </div>

        <div class="mt-16 pt-8 border-t border-slate-200 text-center">
          <p class="text-xs text-slate-400">
            &copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved. Specialist Clinics, Karachi.
          </p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed inset-x-0 bottom-0 z-50 bg-white/90 backdrop-blur-md border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom,16px)] md:hidden">
      <div class="grid grid-cols-2 gap-4">
        <UButton 
          size="lg" 
          color="gray" 
          variant="outline" 
          :to="externalMapsLink"
          target="_blank"
          label="Directions"
          icon="i-lucide-map-pin"
          class="justify-center"
        />
        <UButton 
          size="lg" 
          color="sky" 
          class="bg-(--brand) justify-center"
          :to="`tel:${b?.phone}`"
          label="Call Now"
          icon="i-lucide-phone"
        />
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #0ea5e9;
  --brand-dark: #0284c7;
  --brand-soft: #f0f9ff;
  --brand-ink: #075985;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

.text-pretty { text-wrap: pretty; }
.text-balance { text-wrap: balance; }
</style>
`
