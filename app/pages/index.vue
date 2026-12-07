<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg, defineWebPage, defineWebSite } from '#imports'

/**
 * REFINE DENTISTRY - LANDING PAGE
 * 
 * Technical Stack: Nuxt 4, Vue 3, Nuxt UI, Tailwind CSS v4.
 * Design: Professional, clinical, trust-focused.
 * Conversion: Phone-call and directions centered.
 */

definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive Helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const b = computed(() => {
  const d = rawData.value || {}
  return {
    title: cleanString(d.title) || 'Refine Dentistry',
    category: cleanString(d.category) || 'Dental Clinic',
    categories: safeArray<string>(d.categories),
    description: cleanString(d.description),
    phone: cleanString(d.phone),
    address: cleanString(d.address),
    complete_address: d.complete_address || {},
    latitude: safeNumber(d.latitude),
    longitude: safeNumber(d.longitude ?? d.longtitude),
    review_count: safeNumber(d.review_count),
    review_rating: safeNumber(d.review_rating),
    reviews: safeArray<any>(d.user_reviews),
    images: safeArray<string>(d.images),
    thumbnail: cleanString(d.thumbnail),
    open_hours: d.open_hours || {},
    about: safeArray<any>(d.about),
    link: cleanString(d.link)
  }
})

// SEO & Metadata
const pageTitle = `${b.value.title} | ${b.value.category} in Karachi`
const pageDesc = `Refine Dentistry in Karachi offers premium dental care. Led by Dr. Zohair Waheed, we specialize in fillings, smile restorations, and hygiene. 5.0 star rated professional dentistry.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// Schema.org
useSchemaOrg([
  defineWebSite({
    name: b.value.title
  }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: b.value.title,
    description: pageDesc,
    url: b.value.link,
    telephone: b.value.phone,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.complete_address.street,
      addressLocality: b.value.complete_address.city,
      postalCode: b.value.complete_address.postal_code,
      addressCountry: b.value.complete_address.country
    },
    geo: b.value.latitude && b.value.longitude ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    aggregateRating: b.value.review_rating ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined,
    openingHoursSpecification: Object.entries(b.value.open_hours).map(([day, times]) => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: day,
      opens: Array.isArray(times) && times[0] !== 'Closed' ? times[0].split('–')[0] : undefined,
      closes: Array.isArray(times) && times[0] !== 'Closed' ? times[0].split('–')[1] : undefined
    })).filter(spec => spec.opens)
  })
])

// Component Logic
const isMobileMenuOpen = ref(false)
const today = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
  
  // Accessibility: Close menu on ESC
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMobileMenuOpen.value = false
  })
})

const services = [
  { title: 'General Dentistry', desc: 'Comprehensive oral exams and pain-free fillings using modern equipment.', icon: 'i-lucide-stethoscope' },
  { title: 'Smile Restoration', desc: 'Specialized aesthetic procedures to restore function and beauty to your smile.', icon: 'i-lucide-sparkles' },
  { title: 'Oral Hygiene', desc: 'Professional cleaning and expert post-care tips for long-term dental health.', icon: 'i-lucide-shield-check' },
  { title: 'Professional Consultation', desc: 'Detailed treatment plans with clear communication and personal care.', icon: 'i-lucide-users' }
]

const galleryImages = computed(() => {
  const imgs = [...b.value.images]
  if (b.value.thumbnail) imgs.unshift(b.value.thumbnail)
  // Add review images
  b.value.reviews.forEach(r => {
    if (Array.isArray(r.Images)) imgs.push(...r.Images)
  })
  return Array.from(new Set(imgs)).slice(0, 9)
})

const mapsUrl = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.latitude},${b.value.longitude}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
})

const embedMapsUrl = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps/embed?pb=!1m14!1m8!1m3!1d14482.4!2d${b.value.longitude}!3d${b.value.latitude}!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s${b.value.complete_address.postal_code}!2z${b.value.title}!5e0!3m2!1sen!2spk!4v1700000000000!5m2!1sen!2spk`
  }
  return null
})

// UI Interaction
const closeMenu = () => { isMobileMenuOpen.value = false }
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans antialiased" 
       style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-100 bg-white p-4 shadow-lg rounded-lg border border-slate-200">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100 shadow-sm">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between" aria-label="Main navigation">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center shrink-0">
            <UIcon name="i-lucide-activity" class="size-6 text-white" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ b.title }}</span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Location</a>
          <a v-if="b.phone" :href="`tel:${b.phone}`" 
             class="inline-flex items-center px-5 py-2.5 bg-(--brand) hover:bg-(--brand-dark) text-white text-sm font-semibold rounded-full transition-all shadow-sm hover:shadow-md active:scale-95">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Toggle -->
        <button @click="isMobileMenuOpen = !isMobileMenuOpen" 
                class="md:hidden p-2 text-slate-600 focus:outline-hidden"
                :aria-expanded="isMobileMenuOpen"
                aria-controls="mobile-menu">
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <transition enter-active-class="transition duration-200 ease-out" 
                  enter-from-class="opacity-0 -translate-y-4" 
                  enter-to-class="opacity-100 translate-y-0" 
                  leave-active-class="transition duration-150 ease-in" 
                  leave-from-class="opacity-100 translate-y-0" 
                  leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMobileMenuOpen" id="mobile-menu" class="md:hidden absolute top-20 left-0 w-full bg-white border-b border-slate-100 shadow-xl px-4 py-8 flex flex-col gap-6">
          <a href="#services" @click="closeMenu" class="text-lg font-semibold text-slate-900 border-b border-slate-50 pb-2">Our Services</a>
          <a href="#reviews" @click="closeMenu" class="text-lg font-semibold text-slate-900 border-b border-slate-50 pb-2">Customer Feedback</a>
          <a href="#location" @click="closeMenu" class="text-lg font-semibold text-slate-900 border-b border-slate-50 pb-2">Location & Hours</a>
          <div class="flex flex-col gap-3 pt-4">
            <a v-if="b.phone" :href="`tel:${b.phone}`" class="w-full text-center py-4 bg-(--brand) text-white rounded-xl font-bold shadow-lg">
              Call to Book
            </a>
            <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="w-full text-center py-4 border border-slate-200 rounded-xl font-bold text-slate-700">
              Get Directions
            </a>
          </div>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 md:pt-24 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="max-w-2xl">
              <UBadge variant="subtle" color="primary" class="mb-6 px-3 py-1 rounded-full uppercase tracking-wider text-xs font-bold">
                {{ b.category }} in {{ b.complete_address.city || 'Karachi' }}
              </UBadge>
              <h1 class="text-5xl md:text-7xl font-extrabold text-slate-900 leading-[1.1] mb-8 text-balance">
                Your Perfect Smile, <span class="text-(--brand)">Refined.</span>
              </h1>
              <p class="text-xl text-slate-600 mb-10 leading-relaxed max-w-lg text-pretty">
                Professional dental care in the heart of Karachi. Specializing in modern treatments with a personal touch to ensure your oral health is handled with artistry and precision.
              </p>
              
              <div class="flex flex-wrap gap-4">
                <a v-if="b.phone" :href="`tel:${b.phone}`" 
                   class="inline-flex items-center gap-2 px-8 py-4 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-2xl transition-all shadow-xl hover:shadow-2xl active:scale-95 text-lg">
                  <UIcon name="i-lucide-phone" class="size-5" />
                  Call Now
                </a>
                <a href="#services" 
                   class="inline-flex items-center gap-2 px-8 py-4 bg-white border-2 border-slate-200 hover:border-(--brand) text-slate-700 font-bold rounded-2xl transition-all text-lg">
                  Explore Services
                </a>
              </div>

              <!-- Trust Signal -->
              <div v-if="b.review_rating" class="mt-12 flex items-center gap-6 p-4 bg-(--brand-soft) rounded-2xl border border-(--brand)/10 w-fit">
                <div class="flex -space-x-2">
                  <div v-for="i in 3" :key="i" class="size-10 rounded-full border-2 border-white bg-slate-200 overflow-hidden">
                    <img :src="b.reviews[i-1]?.ProfilePicture || `https://ui-avatars.com/api/?name=${b.reviews[i-1]?.Name || 'U'}`" alt="" class="size-full object-cover">
                  </div>
                </div>
                <div>
                  <div class="flex items-center gap-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-(--brand) text-(--brand)" />
                  </div>
                  <p class="text-sm font-bold text-(--brand-ink)">{{ b.review_rating }} Rating from {{ b.review_count }} patients</p>
                </div>
              </div>
            </div>

            <div class="relative lg:h-[600px]">
              <div class="absolute -top-10 -right-10 size-64 bg-(--brand-soft) rounded-full blur-3xl opacity-60"></div>
              <div class="relative h-full w-full rounded-3xl overflow-hidden shadow-2xl border-8 border-white bg-slate-100">
                <img v-if="b.thumbnail" :src="b.thumbnail" :alt="b.title" 
                     class="size-full object-cover" 
                     fetchpriority="high"
                     decoding="async"
                     referrerpolicy="no-referrer">
                <div v-else class="size-full flex items-center justify-center bg-linear-to-br from-(--brand) to-(--brand-dark)">
                  <UIcon name="i-lucide-activity" class="size-32 text-white/20" />
                </div>
              </div>
              <!-- Floating Highlights -->
              <div class="absolute bottom-10 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-slate-50 hidden md:block">
                <div class="flex items-center gap-4">
                  <div class="size-12 bg-green-50 text-green-600 rounded-xl flex items-center justify-center">
                    <UIcon name="i-lucide-check-circle" class="size-6" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Modern Technology</p>
                    <p class="text-xs text-slate-500 italic">Advanced diagnostic tools</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 border-y border-slate-100 bg-slate-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-3xl font-black text-slate-900 mb-1">5.0</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wide">Patient Rating</p>
            </div>
            <div class="text-center border-l border-slate-200">
              <p class="text-3xl font-black text-slate-900 mb-1">Modern</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wide">Dental Tech</p>
            </div>
            <div class="text-center border-l border-slate-200">
              <p class="text-3xl font-black text-slate-900 mb-1">Karachi</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wide">Prime Location</p>
            </div>
            <div class="text-center border-l border-slate-200">
              <p class="text-3xl font-black text-slate-900 mb-1">Professional</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wide">Medical Care</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="mb-16 text-center">
            <h2 class="text-3xl md:text-5xl font-black text-slate-900 mb-6">Expert Dental Services</h2>
            <p class="text-lg text-slate-600 max-w-2xl mx-auto">
              We offer a wide range of dental treatments focused on precision, comfort, and aesthetics.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="s in services" :key="s.title" 
                 class="group p-8 bg-white border border-slate-100 rounded-3xl shadow-sm hover:shadow-xl transition-all hover:-translate-y-1">
              <div class="size-14 bg-(--brand-soft) text-(--brand-ink) rounded-2xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="s.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">{{ s.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ s.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Why Us Section -->
      <section class="py-24 bg-slate-900 text-white overflow-hidden relative">
        <div class="absolute top-0 right-0 size-96 bg-(--brand) blur-[140px] opacity-20 -mr-48 -mt-48"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-20 items-center">
            <div>
              <h2 class="text-3xl md:text-5xl font-black mb-8">Refining Your Dental Experience.</h2>
              <div class="space-y-6 text-slate-300 text-lg leading-relaxed">
                <p>
                  At <span class="text-white font-bold">{{ b.title }}</span>, we believe dentistry is an art form. Led by <span class="text-white">Dr. Zohair Waheed</span>, a master at his art, our clinic is dedicated to providing thorough professional care.
                </p>
                <p>
                  Our team, including experts like <span class="text-white">Dr. Ayesha</span>, goes beyond standard procedures by offering personalized hygiene education and modern treatment solutions. We pride ourselves on clear communication and creating a comfortable environment for every patient.
                </p>
              </div>

              <div class="mt-12 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div v-for="opt in b.about[0]?.options?.filter(o => o.enabled)" :key="opt.name" 
                     class="flex items-center gap-3 p-4 bg-white/5 border border-white/10 rounded-2xl">
                  <UIcon name="i-lucide-check-circle" class="text-(--brand) size-5 shrink-0" />
                  <span class="text-sm font-medium">{{ opt.name }}</span>
                </div>
              </div>
            </div>

            <div class="grid grid-cols-2 gap-4">
              <div class="space-y-4 pt-12">
                <div class="bg-slate-800 h-64 rounded-3xl overflow-hidden group">
                  <img v-if="galleryImages[1]" :src="galleryImages[1]" alt="Dental facility" class="size-full object-cover grayscale hover:grayscale-0 transition-all duration-500">
                </div>
                <div class="bg-(--brand) p-8 rounded-3xl">
                  <p class="text-4xl font-black mb-2">100%</p>
                  <p class="text-sm font-bold uppercase opacity-80">Cleanliness & Safety</p>
                </div>
              </div>
              <div class="space-y-4">
                <div class="bg-slate-800 p-8 rounded-3xl border border-white/10">
                  <UIcon name="i-lucide-smile" class="size-10 text-(--brand) mb-4" />
                  <p class="text-lg font-bold leading-tight">Patient-Centric Care Model</p>
                </div>
                <div class="bg-slate-800 h-80 rounded-3xl overflow-hidden">
                  <img v-if="galleryImages[0]" :src="galleryImages[0]" alt="Treatment Room" class="size-full object-cover opacity-80">
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 3" class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-6 mb-12">
            <div>
              <h2 class="text-3xl md:text-5xl font-black text-slate-900 mb-4 tracking-tight">Our Clinic</h2>
              <p class="text-lg text-slate-500">A space designed for precision and patient comfort.</p>
            </div>
          </div>

          <div class="columns-2 md:columns-3 gap-6 space-y-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" 
                 class="relative rounded-3xl overflow-hidden group bg-slate-100 ring-1 ring-slate-100 break-inside-avoid">
              <img :src="img" 
                   alt="Clinic Gallery" 
                   class="w-full object-cover hover:scale-105 transition-transform duration-700" 
                   loading="lazy"
                   referrerpolicy="no-referrer"
                   @error="(e) => (e.target as HTMLElement).style.display = 'none'">
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-5xl font-black text-slate-900 mb-4">Patient Experiences</h2>
            <div class="flex items-center justify-center gap-2 mb-2">
              <div class="flex gap-0.5">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-amber-400 text-amber-400" />
              </div>
              <span class="text-2xl font-black text-slate-900">{{ b.review_rating }}</span>
            </div>
            <p class="text-slate-500 font-medium">100% Satisfaction based on {{ b.review_count }} reviews</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="r in b.reviews.slice(0, 6)" :key="r.review_id" 
                 class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 flex flex-col justify-between h-full">
              <div>
                <div class="flex gap-0.5 mb-6">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                         :class="['size-4', i <= r.Rating ? 'fill-amber-400 text-amber-400' : 'text-slate-200']" />
                </div>
                <p class="text-slate-700 text-lg leading-relaxed italic mb-8">"{{ r.Description || r.text_original }}"</p>
              </div>
              <div class="flex items-center gap-4 pt-6 border-t border-slate-50">
                <UAvatar :src="r.ProfilePicture" :alt="r.Name" size="lg" />
                <div>
                  <p class="font-bold text-slate-900 leading-none">{{ r.Name }}</p>
                  <p class="text-sm text-slate-400 mt-1">{{ r.When }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Contact Section -->
      <section id="location" class="py-24 scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:items-start">
            
            <!-- Info Column -->
            <div class="lg:col-span-5 space-y-12">
              <div>
                <h2 class="text-3xl md:text-5xl font-black text-slate-900 mb-8">Visit Us</h2>
                <div class="space-y-6">
                  <div class="flex gap-4">
                    <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <p class="font-bold text-slate-900 mb-1">Our Clinic</p>
                      <p class="text-slate-600 leading-snug">{{ b.address }}</p>
                      <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="mt-4 inline-flex items-center gap-1 text-(--brand-ink) font-bold hover:underline">
                        Get Directions <UIcon name="i-lucide-external-link" class="size-4" />
                      </a>
                    </div>
                  </div>

                  <div class="flex gap-4">
                    <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <p class="font-bold text-slate-900 mb-1">Call for Booking</p>
                      <p class="text-slate-600 text-lg">{{ b.phone }}</p>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Opening Hours -->
              <div class="bg-slate-50 p-8 rounded-3xl border border-slate-100">
                <h3 class="text-xl font-bold mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                  Clinic Hours
                </h3>
                <div class="space-y-3">
                  <div v-for="(hours, day) in b.open_hours" :key="day" 
                       class="flex justify-between items-center text-sm py-2 border-b border-slate-200/50 last:border-0"
                       :class="{ 'text-(--brand) font-bold': day === today }">
                    <span class="capitalize">{{ day }}</span>
                    <span>{{ Array.isArray(hours) ? hours[0] : 'Closed' }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map Column -->
            <div class="lg:col-span-7 h-[400px] lg:h-[600px] rounded-3xl overflow-hidden border-8 border-slate-50 shadow-inner bg-slate-100">
              <iframe v-if="embedMapsUrl" 
                      :src="embedMapsUrl" 
                      class="size-full border-0" 
                      allowfullscreen 
                      loading="lazy" 
                      referrerpolicy="no-referrer-when-downgrade"
                      aria-label="Google Maps Location">
              </iframe>
              <div v-else class="size-full flex flex-col items-center justify-center p-8 text-center bg-slate-100">
                <UIcon name="i-lucide-map-pin-off" class="size-16 text-slate-300 mb-4" />
                <p class="text-slate-400 font-medium">Map view not available. Visit us at Zamzama Blvd.</p>
                <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="mt-4 px-6 py-3 bg-(--brand) text-white rounded-xl font-bold">
                  Open External Map
                </a>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-black text-slate-900 mb-4">Common Questions</h2>
          </div>
          
          <UAccordion color="white" variant="ghost" :items="[
            { label: 'What kind of procedures do you perform?', content: 'We offer general dentistry including professional cleaning, modern fillings, and advanced smile restoration procedures led by Dr. Zohair Waheed.' },
            { label: 'Are your facilities accessible?', content: 'Yes, Refine Dentistry is wheelchair accessible, including restrooms and clinical seating areas.' },
            { label: 'How can I book an appointment?', content: 'You can call us directly at ' + b.phone + '. Our staff is super professional and will help you find the best time for your visit.' },
            { label: 'What are your clinic hours?', content: 'We are open Monday to Saturday, from 11:00 AM to 8:00 PM. We are closed on Sundays.' },
            { label: 'Where is the clinic located?', content: 'We are located at Building #18-E, 5 Zamzama Blvd, Phase Zamzama Commercial Area, DHA, Karachi.' }
          ]" />
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-white pt-24 pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 pb-16 border-b border-white/5">
          <div class="md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-(--brand) rounded flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-5 text-white" />
              </div>
              <span class="text-xl font-bold tracking-tight">{{ b.title }}</span>
            </div>
            <p class="text-slate-400 max-w-sm text-sm leading-relaxed">
              Premium dental care in DHA, Karachi. Committed to excellence in dentistry and patient satisfaction through professional care and modern equipment.
            </p>
          </div>
          <div>
            <h4 class="font-bold text-sm uppercase tracking-widest text-slate-500 mb-6">Navigation</h4>
            <ul class="space-y-3 text-slate-400 text-sm font-medium">
              <li><a href="#content" class="hover:text-white transition-colors">Home</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold text-sm uppercase tracking-widest text-slate-500 mb-6">Location</h4>
            <p class="text-slate-400 text-sm leading-relaxed mb-4">
              Building #18-E, 5 Zamzama Blvd<br>
              DHA Phase V, Karachi, PK
            </p>
            <p class="text-slate-400 text-sm font-bold">{{ b.phone }}</p>
          </div>
        </div>
        <div class="pt-12 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-slate-600 text-xs font-medium uppercase tracking-widest">
            &copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.
          </p>
          <div class="flex gap-8 text-slate-600 text-xs font-bold">
            <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-white">GOOGLE MAPS</a>
            <span class="hidden md:inline">|</span>
            <a v-if="b.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-white">GOOGLE PROFILE</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 shadow-2xl px-4 pt-3 pb-[calc(env(safe-area-inset-bottom)+12px)]">
      <div class="flex gap-3 max-w-lg mx-auto">
        <a v-if="b.phone" :href="`tel:${b.phone}`" 
           class="flex-1 flex items-center justify-center gap-2 bg-(--brand) text-white font-bold py-4 rounded-xl shadow-lg shadow-(--brand)/20 active:scale-95 transition-transform">
          <UIcon name="i-lucide-phone-call" class="size-5" />
          Call
        </a>
        <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" 
           class="flex-1 flex items-center justify-center gap-2 bg-slate-900 text-white font-bold py-4 rounded-xl active:scale-95 transition-transform">
          <UIcon name="i-lucide-map" class="size-5" />
          Map
        </a>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --primary: 171 77% 35%; /* Tailwind Teal 600 */
}

/* Custom Scrollbar */
::-webkit-scrollbar {
  width: 8px;
}
::-webkit-scrollbar-track {
  background: #f8fafc;
}
::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 10px;
}
::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
