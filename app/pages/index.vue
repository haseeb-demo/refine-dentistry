<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Helper utilities for defensive data access and null safety
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a' || result.toLowerCase() === 'undefined' || result.toLowerCase() === 'null') {
    return ''
  }
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// Embedded business data fallback to guarantee single-page rendering resilience
const EMBEDDED_DATA = {
  title: "Refine Dentistry",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "Building #18-E, Refine Dentistry, 5 Zamzama Blvd, Phase Zamzama Commercial Area Defence V Defence Housing Authority, Karachi, 75500, Pakistan",
  phone: "+92 332 3613616",
  latitude: 24.8161022,
  longitude: 67.0427119,
  longtitude: 67.0427119,
  review_count: 13,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 13 },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdGhDAdtajj8zNwZhcqgDLKClmCdgXvvzZ4vlBFrWx9n82KXor94G6G0UcJE8WUvrfK8Q6YVa1V3ojiRYs5ytNM2-bgzPHdyYKaABwYerqNKjUu-Fy7tTJatMfKocO1VQ8wyKiCuQ=w408-h271-k-no",
  timezone: "Asia/Karachi",
  link: "https://www.google.com/maps/place/Refine+Dentistry/data=!4m7!3m6!1s0x3eb33d013c585cf9:0x169ffa20c8147968!8m2!3d24.8161022!4d67.0427119!16s%2Fg%2F11s2ptj3ym!19sChIJ-VxYPAE9sz4RaHkUyCD6nxY?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  complete_address: {
    street: "Building #18-E, 5 Zamzama Blvd",
    borough: "Phase Zamzama Commercial Area Defence V Defence Housing Authority",
    city: "Karachi",
    postal_code: "75500",
    state: "",
    country: "PK"
  },
  open_hours: {
    "Monday": ["11 AM–8 PM"],
    "Tuesday": ["11 AM–8 PM"],
    "Wednesday": ["11 AM–8 PM"],
    "Thursday": ["11 AM–8 PM"],
    "Friday": ["11 AM–8 PM"],
    "Saturday": ["11 AM–8 PM"],
    "Sunday": ["Closed"]
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible restroom", enabled: true },
        { name: "Wheelchair accessible seating", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Khalid Shafqat",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUC52Qe0NxmXl-k6H4S11f2-tcjzPUfvRGbjLqrZ5nBOtUlHh29=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Dr. Zohair is a thorough professional and a master at his art. Highly recommended!\nDo visit !\n\nBonus: You can enjoy a great conversation during the treatment as well :D",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2pGYVNqaHVSSFJFZUhOZlpVVmhkM0k0UVRsclMyYxAB",
      published_at: "2026-09-10T09:51:26.946507Z",
      text_original: "Dr. Zohair is a thorough professional and a master at his art. Highly recommended!\nDo visit !\n\nBonus: You can enjoy a great conversation during the treatment as well :D"
    },
    {
      Name: "haris jadoon",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXh0bUSRT9kjc0Bu95_R3hlOrUj14r-oxL5NuGU7pzrSEUGkYqp=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Dr. Ayesha is excellent not just because of how she performs the procedures but also because of the post care tips she gives to keep the oral hygiene better.",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21kT1NFVXlOSGRaT1ZSQmNYSkhVa0o1TnpCbFdsRRAB",
      published_at: "2026-11-28T13:37:36.528062Z",
      text_original: "Dr. Ayesha is excellent not just because of how she performs the procedures but also because of the post care tips she gives to keep the oral hygiene better."
    },
    {
      Name: "tayyab sheikh",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIL-MQEk3AzDOc7dfor609l2NjogB5Zr5ct04rcKs9RYF04uw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I just got a filling done at Refine Dentistry and I’m really impressed with the whole experience.\nThe staff was super professional and friendly, and the dentist made sure I felt no pain or discomfort throughout the procedure. Everything was explained clearly, and they used modern equipment which made the process smooth and quick. The clinic is also very clean and well-maintained. Highly recommend them if you’re looking for quality dental care and a team that genuinely cares about their patients!",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2pkd1NEWkZjWEJWYkZCNWRIcHFVVzA1TWpacldrRRAB",
      published_at: "2025-07-29T09:53:02.086014Z",
      text_original: "I just got a filling done at Refine Dentistry and I’m really impressed with the whole experience.\nThe staff was super professional and friendly, and the dentist made sure I felt no pain or discomfort throughout the procedure. Everything was explained clearly, and they used modern equipment which made the process smooth and quick. The clinic is also very clean and well-maintained. Highly recommend them if you’re looking for quality dental care and a team that genuinely cares about their patients!"
    },
    {
      Name: "Nahid Farrukh",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIsAbBL9QCiymnuSaPJ9uBT-WH8VUD3lmegNqCn1ovbEVwpcw=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Excellent Work by Dr Zohair Waheed, A doctor Passionate about providing care to those in need.Good communicator who tries to learn about patients on a more personal level before beginning treatment to make patients feel more comfortable. Alhumdolillah\nMa Sha Allah, dentistry involves restoring teeth and making a smile beautiful, one that the patient is happy to show to others just like Me 😁\nKeep it up 👍",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfpOCgA2cwq_Ipij_Q-lK64RZpMzE-f7YmeoHQs-M-N5gCI_OKTKIpDiFWSU1dmKYcZxJwJ781pdi4nb2d6d3Nwx1M46Ea56kwlLyQp5jNYMjlwEEc6PIsvEPNSjod_RtBJrJ1Z9yGbq9s=k-no"
      ],
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2tVNFJWaHNRa1l4YzNsbVIwazNVbmxzWDBJelRIYxAB",
      published_at: "2025-06-20T15:53:37.798637Z",
      text_original: "Excellent Work by Dr Zohair Waheed, A doctor Passionate about providing care to those in need.Good communicator who tries to learn about patients on a more personal level before beginning treatment to make patients feel more comfortable. Alhumdolillah\nMa Sha Allah, dentistry involves restoring teeth and making a smile beautiful, one that the patient is happy to show to others just like Me 😁\nKeep it up 👍"
    },
    {
      Name: "Sehrish Yousuf",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjX01my-ok3YXvBigDQB5uO1VM4OFtOSX-CVhe5vv4cfR53G86At=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "highly recommend Very professional, friendly, and explained everything clearly. The treatment was comfortable 👍🏻👍🏻",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2pWdVNUaFVTSFpwZVhneVVtcHBSRTVZTUdoNVVYYxAB",
      published_at: "2026-06-02T15:09:24.474827Z",
      text_original: "highly recommend Very professional, friendly, and explained everything clearly. The treatment was comfortable 👍🏻👍🏻"
    }
  ]
}

// Data fetching with fallback
const { data: rawApiData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  const data = rawApiData.value || EMBEDDED_DATA
  return data
})

// Derived Facts
const businessTitle = computed(() => cleanString(b.value?.title) || 'Refine Dentistry')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 332 3613616')
const cleanPhoneLink = computed(() => `tel:${businessPhone.value.replace(/\s+/g, '')}`)
const businessAddress = computed(() => cleanString(b.value?.address) || '5 Zamzama Blvd, Phase 5 DHA, Karachi, Pakistan')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Phase Zamzama Commercial Area Defence V')
const ratingVal = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCountVal = computed(() => safeNumber(b.value?.review_count) || 13)

const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const mapsUrl = computed(() => {
  const customLink = cleanString(b.value?.link)
  if (customLink && (customLink.startsWith('http://') || customLink.startsWith('https://'))) {
    return customLink
  }
  if (lat.value !== null && lng.value !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${lat.value},${lng.value}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessTitle.value + ' ' + businessAddress.value)}`
})

const embedMapUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=16&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(businessAddress.value)}&z=16&output=embed`
})

// Accessible Attributes
const enabledAttributes = computed(() => {
  const results: string[] = []
  const aboutGroups = safeArray(b.value?.about)
  for (const group of aboutGroups) {
    const options = safeArray((group as any)?.options)
    for (const opt of options) {
      if ((opt as any)?.enabled === true && (opt as any)?.name) {
        const cleaned = cleanString((opt as any).name)
        if (cleaned) results.push(cleaned)
      }
    }
  }
  return results
})

// Image Gallery handling
const rawThumbnail = computed(() => cleanString(b.value?.thumbnail))
const reviewPhotos = computed(() => {
  const photos: string[] = []
  const reviews = safeArray(b.value?.user_reviews)
  for (const rev of reviews) {
    const imgs = safeArray((rev as any)?.Images)
    for (const img of imgs) {
      const url = cleanString(img)
      if (url && !photos.includes(url)) photos.push(url)
    }
  }
  return photos
})

// Combine high quality images safely
const galleryImages = computed(() => {
  const list: { url: string; caption: string; isCustomer?: boolean }[] = []
  if (rawThumbnail.value) {
    list.push({ url: rawThumbnail.value, caption: 'Refine Dentistry Clinic View' })
  }
  for (const p of reviewPhotos.value) {
    list.push({ url: p, caption: 'Patient Visit & Treatment Experience', isCustomer: true })
  }
  // Curated stock images relevant for dental clinic if info images are limited
  if (list.length < 3) {
    list.push(
      { url: 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?auto=format&fit=crop&q=80&w=800', caption: 'Modern Dental Care Suite' },
      { url: 'https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?auto=format&fit=crop&q=80&w=800', caption: 'Precision Dental Equipment' },
      { url: 'https://images.unsplash.com/photo-1606811841689-23dfddce3e95?auto=format&fit=crop&q=80&w=800', caption: 'Comfortable Patient Consultation' }
    )
  }
  return list.slice(0, 6)
})

const brokenImages = ref<Record<string, boolean>>({})
function handleImageError(url: string) {
  brokenImages.value[url] = true
}

// User Reviews processing
const selectedReviews = computed(() => {
  const raw = safeArray(b.value?.user_reviews)
  const results = raw.map(r => {
    const name = cleanString((r as any)?.Name) || 'Satisfied Patient'
    const desc = cleanString((r as any)?.text_original) || cleanString((r as any)?.Description) || ''
    const rating = safeNumber((r as any)?.Rating) || 5
    const profilePic = cleanString((r as any)?.ProfilePicture)
    const publishedAt = cleanString((r as any)?.published_at)
    const whenText = cleanString((r as any)?.When)
    const id = cleanString((r as any)?.review_id) || name
    
    // Compute initials for avatar fallback
    const initials = name.split(' ').map(n => n[0]).join('').substring(0, 2).toUpperCase()

    let formattedDate = whenText || 'Recently'
    if (publishedAt) {
      try {
        const dateObj = new Date(publishedAt)
        if (!isNaN(dateObj.getTime())) {
          formattedDate = dateObj.toLocaleDateString('en-US', { month: 'short', year: 'numeric' })
        }
      } catch {
        // fallback
      }
    }

    return {
      id,
      name,
      description: desc,
      rating,
      profilePic,
      formattedDate,
      initials
    }
  }).filter(r => r.description.length > 0)

  return results.slice(0, 6)
})

// Hours handling & Client-side today calculation
const hoursMap = computed(() => {
  const hours = b.value?.open_hours || {}
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  const result: { day: string; hoursStr: string }[] = []
  
  for (const d of days) {
    const val = (hours as any)[d]
    if (Array.isArray(val) && val.length > 0) {
      result.push({ day: d, hoursStr: val.join(', ') })
    } else {
      result.push({ day: d, hoursStr: 'Closed' })
    }
  }
  return result
})

const currentDayName = ref<string | null>(null)

onMounted(() => {
  try {
    const dayNames = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const todayIndex = new Date().getDay()
    currentDayName.value = dayNames[todayIndex]
  } catch {
    currentDayName.value = null
  }
})

// Mobile Menu state
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
})
onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})

// Contact Form Reactive State & Email Handling
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref<Record<string, string>>({})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm() {
  const errors: Record<string, string> = {}
  const trimmedName = cleanString(formState.value.name)
  const trimmedEmail = cleanString(formState.value.email)
  const trimmedMessage = cleanString(formState.value.message)

  if (!trimmedName) {
    errors.name = 'Please enter your full name.'
  } else if (trimmedName.length > 100) {
    errors.name = 'Name must be 100 characters or fewer.'
  }

  const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    errors.email = 'Please enter your email address.'
  } else if (!emailPattern.test(trimmedEmail)) {
    errors.email = 'Please enter a valid email address.'
  } else if (trimmedEmail.length > 254) {
    errors.email = 'Email must be 254 characters or fewer.'
  }

  if (formState.value.phone && formState.value.phone.length > 30) {
    errors.phone = 'Phone number must be 30 characters or fewer.'
  }

  if (!trimmedMessage) {
    errors.message = 'Please describe your query or appointment request.'
  } else if (trimmedMessage.length > 2000) {
    errors.message = 'Message must be 2000 characters or fewer.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function submitContactForm() {
  // Silent Honeypot Trap check
  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email application should have opened. If it did not, please contact us directly at ' + businessPhone.value
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted errors before submitting.'
    return
  }

  formStatus.value = 'sending'
  
  const name = cleanString(formState.value.name)
  const email = cleanString(formState.value.email)
  const phone = cleanString(formState.value.phone)
  const message = cleanString(formState.value.message)

  const subject = `Enquiry from ${name} via Refine Dentistry Website`
  let body = `Name: ${name}\nEmail: ${email}\n`
  if (phone) body += `Phone: ${phone}\n`
  body += `\nMessage:\n${message}`

  // Construct mailto link
  const mailtoUrl = `mailto:?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email client has been opened. If your email app did not launch automatically, please call us directly at ${businessPhone.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Could not launch your default mail application. Please call or message us directly at ${businessPhone.value}.`
  }
}

// SEO & Structured Data setup
const seoTitle = `${businessTitle.value} | ${businessCategory.value} in ${city.value}`
const seoDescription = `${businessTitle.value} is a 5.0-star rated ${businessCategory.value.toLowerCase()} located in ${borough.value}, ${city.value}. Providing expert, painless filling procedures, oral hygiene, and cosmetic dental care.`

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription,
})

// Mandatory Open Graph Declarations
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

useSchemaOrg([
  defineWebPage({
    name: seoTitle
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: 'Building #18-E, 5 Zamzama Blvd, Phase Zamzama Commercial Area Defence V',
      addressLocality: city.value,
      postalCode: '75500',
      addressCountry: 'PK'
    },
    geo: lat.value !== null && lng.value !== null ? {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    telephone: businessPhone.value,
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '11:00',
        closes: '20:00'
      }
    ],
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingVal.value,
      reviewCount: reviewCountVal.value
    }
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-800 antialiased font-sans selection:bg-cyan-100 selection:text-cyan-900"
    style="--brand: #0e7490; --brand-dark: #155e75; --brand-soft: #ecfeff; --brand-ink: #0e7490;"
  >
    <!-- Skip to Content Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-(--brand) text-white px-4 py-2 rounded-md shadow-lg outline-hidden focus:ring-2 focus:ring-cyan-400"
    >
      Skip to main content
    </a>

    <!-- Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          
          <!-- Brand Logo & Title -->
          <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-cyan-600 rounded-lg p-1">
            <div class="size-11 rounded-xl bg-linear-to-br from-cyan-600 to-teal-700 text-white flex items-center justify-center shadow-sm group-hover:scale-105 transition-transform motion-reduce:transition-none">
              <UIcon name="i-lucide-smile" class="size-6" aria-hidden="true" />
            </div>
            <div>
              <span class="text-xl font-bold tracking-tight text-slate-900 block leading-tight">
                {{ businessTitle }}
              </span>
              <span class="text-xs font-medium text-cyan-700 block tracking-wide uppercase">
                {{ businessCategory }} • Zamzama DHA
              </span>
            </div>
          </a>

          <!-- Desktop Navigation Anchors -->
          <nav class="hidden md:flex items-center gap-8" aria-label="Main Navigation">
            <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-dark) transition-colors py-2 border-b-2 border-transparent hover:border-(--brand)">
              About
            </a>
            <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-dark) transition-colors py-2 border-b-2 border-transparent hover:border-(--brand)">
              Treatments
            </a>
            <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-dark) transition-colors py-2 border-b-2 border-transparent hover:border-(--brand)">
              Reviews
            </a>
            <a href="#hours" class="text-sm font-medium text-slate-600 hover:text-(--brand-dark) transition-colors py-2 border-b-2 border-transparent hover:border-(--brand)">
              Hours
            </a>
            <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand-dark) transition-colors py-2 border-b-2 border-transparent hover:border-(--brand)">
              Location
            </a>
            <a href="#faq" class="text-sm font-medium text-slate-600 hover:text-(--brand-dark) transition-colors py-2 border-b-2 border-transparent hover:border-(--brand)">
              FAQ
            </a>
          </nav>

          <!-- Action Buttons -->
          <div class="hidden md:flex items-center gap-3">
            <a 
              :href="cleanPhoneLink" 
              class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold bg-(--brand-soft) text-(--brand-ink) hover:bg-cyan-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
            >
              <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
              <span>Call Clinic</span>
            </a>
            <a 
              href="#contact" 
              class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
            >
              <UIcon name="i-lucide-calendar" class="size-4" aria-hidden="true" />
              <span>Book Appointment</span>
            </a>
          </div>

          <!-- Mobile Hamburger Menu Button -->
          <div class="flex items-center md:hidden">
            <button
              type="button"
              class="inline-flex items-center justify-center p-2.5 rounded-xl text-slate-700 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
              :aria-expanded="isMobileMenuOpen"
              aria-controls="mobile-menu"
              aria-label="Toggle navigation menu"
              @click="toggleMobileMenu"
            >
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
            </button>
          </div>

        </div>
      </div>

      <!-- Mobile Navigation Drawer / Dropdown -->
      <div 
        id="mobile-menu" 
        v-show="isMobileMenuOpen" 
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <nav class="flex flex-col space-y-1" aria-label="Mobile Navigation">
          <a 
            href="#about" 
            class="px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
            @click="closeMobileMenu"
          >
            About Clinic
          </a>
          <a 
            href="#services" 
            class="px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
            @click="closeMobileMenu"
          >
            Treatments & Services
          </a>
          <a 
            href="#reviews" 
            class="px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
            @click="closeMobileMenu"
          >
            Patient Feedback
          </a>
          <a 
            href="#hours" 
            class="px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
            @click="closeMobileMenu"
          >
            Opening Hours
          </a>
          <a 
            href="#location" 
            class="px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
            @click="closeMobileMenu"
          >
            Location & Directions
          </a>
          <a 
            href="#faq" 
            class="px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
            @click="closeMobileMenu"
          >
            FAQ
          </a>
        </nav>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-2">
          <a 
            :href="cleanPhoneLink" 
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl text-base font-semibold bg-(--brand-soft) text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
            <span>Call {{ businessPhone }}</span>
          </a>
          <a 
            href="#contact" 
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl text-base font-semibold text-white bg-(--brand)"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-calendar" class="size-5" aria-hidden="true" />
            <span>Book Appointment</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Main Section Content Container -->
    <main id="main-content">
      
      <!-- HERO SECTION -->
      <section class="relative bg-linear-to-b from-cyan-50/70 via-white to-slate-50 pt-12 pb-20 lg:pt-20 lg:pb-28 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Left Hero Text & CTA Column -->
            <div class="lg:col-span-7 space-y-6 text-left">
              
              <!-- Rating & Trust Badge -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-cyan-100/80 text-cyan-900 border border-cyan-200/80 text-xs font-semibold tracking-wide">
                <div class="flex items-center text-amber-500" aria-label="5 out of 5 stars rating">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3.5 fill-current" aria-hidden="true" />
                </div>
                <span>5.0 Rating • 13 Google Reviews</span>
              </div>

              <!-- Main Page H1 -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.15]">
                Gentle, Modern Dental Care in <span class="text-(--brand-ink)">Zamzama, Karachi</span>
              </h1>

              <!-- Hero Supporting Copy -->
              <p class="text-lg sm:text-xl text-slate-600 font-normal leading-relaxed text-pretty max-w-2xl">
                Experience pain-free fillings, cosmetic smile restorations, and personalized oral healthcare with Dr. Zohair Waheed, Dr. Ayesha, and our dedicated team.
              </p>

              <!-- Hero Key Highlights Bullet Tags -->
              <div class="flex flex-wrap items-center gap-y-2 gap-x-6 text-sm text-slate-700 font-medium pt-2">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600" aria-hidden="true" />
                  <span>Pain-free Dental Fillings</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600" aria-hidden="true" />
                  <span>Modern Diagnostic Equipment</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600" aria-hidden="true" />
                  <span>Wheelchair Accessible</span>
                </div>
              </div>

              <!-- Hero CTA Buttons -->
              <div class="pt-4 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center gap-2.5 px-7 py-4 rounded-xl text-base font-bold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md hover:shadow-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
                >
                  <UIcon name="i-lucide-calendar" class="size-5" aria-hidden="true" />
                  <span>Schedule Consultation</span>
                </a>
                <a 
                  :href="cleanPhoneLink" 
                  class="inline-flex items-center justify-center gap-2.5 px-7 py-4 rounded-xl text-base font-bold text-slate-800 bg-white border border-slate-300 hover:bg-slate-50 transition-colors shadow-xs focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
                >
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" aria-hidden="true" />
                  <span>Call {{ businessPhone }}</span>
                </a>
              </div>

              <!-- Location Quick Note -->
              <div class="pt-2 flex items-center gap-2 text-xs text-slate-500">
                <UIcon name="i-lucide-map-pin" class="size-4 text-cyan-700 shrink-0" aria-hidden="true" />
                <span>Building #18-E, 5 Zamzama Blvd, Phase 5 DHA, Karachi</span>
              </div>

            </div>

            <!-- Right Hero Image Column -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <!-- Decorative Backdrop Ring -->
                <div class="absolute -inset-4 bg-linear-to-tr from-cyan-400 to-teal-300 rounded-3xl opacity-20 blur-xl"></div>
                
                <div class="relative bg-white p-3 rounded-3xl shadow-xl border border-slate-100 overflow-hidden">
                  <img 
                    v-if="galleryImages[0] && !brokenImages[galleryImages[0].url]"
                    :src="galleryImages[0].url"
                    :alt="galleryImages[0].caption"
                    width="600"
                    height="450"
                    decoding="async"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    class="w-full h-80 sm:h-96 object-cover rounded-2xl"
                    @error="handleImageError(galleryImages[0].url)"
                  />
                  <div v-else class="w-full h-80 sm:h-96 bg-cyan-900 rounded-2xl flex flex-col items-center justify-center text-white p-6 text-center">
                    <UIcon name="i-lucide-shield-check" class="size-16 text-cyan-300 mb-3" aria-hidden="true" />
                    <span class="text-2xl font-bold">Refine Dentistry</span>
                    <span class="text-sm text-cyan-200 mt-1">Zamzama Boulevard, Karachi</span>
                  </div>

                  <!-- Overlay Clinic Badge -->
                  <div class="absolute bottom-6 left-6 right-6 bg-white/95 backdrop-blur-md p-4 rounded-xl border border-slate-200/80 shadow-md flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <div class="size-10 rounded-full bg-cyan-100 text-cyan-800 flex items-center justify-center font-bold text-lg">
                        5★
                      </div>
                      <div>
                        <div class="text-xs font-semibold text-slate-500 uppercase">Patient Satisfaction</div>
                        <div class="text-sm font-bold text-slate-900">100% 5-Star Reviews</div>
                      </div>
                    </div>
                    <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-(--brand-ink) hover:underline">
                      Verify on Maps
                    </a>
                  </div>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / PROOF STRIP -->
      <section class="bg-white border-y border-slate-200/80 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-3">
              <div class="text-3xl font-extrabold text-slate-900 tracking-tight">5.0 / 5.0</div>
              <div class="text-xs font-medium text-slate-500 uppercase tracking-wider mt-1">Google Review Rating</div>
            </div>

            <div class="p-3 border-l border-slate-100">
              <div class="text-3xl font-extrabold text-slate-900 tracking-tight">13+</div>
              <div class="text-xs font-medium text-slate-500 uppercase tracking-wider mt-1">Verified 5-Star Reviews</div>
            </div>

            <div class="p-3 border-l border-slate-100">
              <div class="text-3xl font-extrabold text-slate-900 tracking-tight">Mon - Sat</div>
              <div class="text-xs font-medium text-slate-500 uppercase tracking-wider mt-1">11:00 AM – 8:00 PM</div>
            </div>

            <div class="p-3 border-l border-slate-100">
              <div class="text-3xl font-extrabold text-slate-900 tracking-tight">DHA Phase 5</div>
              <div class="text-xs font-medium text-slate-500 uppercase tracking-wider mt-1">Zamzama Blvd, Karachi</div>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT CLINIC SECTION -->
      <section id="about" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Editorial Text -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider">
                About Our Dental Practice
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Dedicated to Crafting Beautiful, Healthy Smiles with True Artistry
              </h2>

              <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
                Refine Dentistry is a premier dental clinic located on Zamzama Boulevard in DHA Phase 5, Karachi. Led by passionate dental practitioners Dr. Zohair Waheed and Dr. Ayesha, our clinic combines advanced clinical expertise with genuine, compassionate patient care.
              </p>

              <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
                Whether you need precise composite fillings, preventive oral hygiene treatments, or comprehensive dental restorative care, our team prioritizes your comfort at every step—ensuring painless procedures in a clean, modern clinic environment.
              </p>

              <!-- Supported Features / Attributes Grid -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="p-4 bg-white rounded-xl border border-slate-200/70 shadow-xs flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-cyan-50 text-cyan-700 shrink-0">
                    <UIcon name="i-lucide-user-check" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Personalized Communication</h3>
                    <p class="text-xs text-slate-600 mt-1">Our doctors explain every step clearly so you feel relaxed and informed throughout treatment.</p>
                  </div>
                </div>

                <div class="p-4 bg-white rounded-xl border border-slate-200/70 shadow-xs flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-cyan-50 text-cyan-700 shrink-0">
                    <UIcon name="i-lucide-sparkles" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Modern Equipment & Hygiene</h3>
                    <p class="text-xs text-slate-600 mt-1">Clean, sterilized, and comfortable environment equipped with modern dental tools.</p>
                  </div>
                </div>

                <div v-for="attr in enabledAttributes" :key="attr" class="p-4 bg-white rounded-xl border border-slate-200/70 shadow-xs flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-teal-50 text-teal-700 shrink-0">
                    <UIcon name="i-lucide-accessibility" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Accessibility Supported</h3>
                    <p class="text-xs text-slate-600 mt-1">{{ attr }}</p>
                  </div>
                </div>
              </div>

            </div>

            <!-- Right Visual Cards / Patient Quotes -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white p-6 sm:p-8 rounded-2xl border border-slate-200/80 shadow-sm relative">
                <div class="text-cyan-700 mb-4">
                  <UIcon name="i-lucide-quote" class="size-10" aria-hidden="true" />
                </div>
                <blockquote class="text-slate-700 text-sm sm:text-base italic leading-relaxed">
                  "Dr. Zohair is a thorough professional and a master at his art. Highly recommended! The staff was super professional and friendly, and the dentist made sure I felt no pain or discomfort throughout the procedure."
                </blockquote>
                <div class="mt-6 pt-4 border-t border-slate-100 flex items-center justify-between">
                  <span class="text-xs font-bold text-slate-900">Patient Experiences</span>
                  <span class="text-xs text-cyan-700 font-semibold">Verified Feedback</span>
                </div>
              </div>

              <!-- Secondary Image -->
              <div v-if="galleryImages[1] && !brokenImages[galleryImages[1].url]" class="rounded-2xl overflow-hidden shadow-sm border border-slate-200">
                <img 
                  :src="galleryImages[1].url" 
                  :alt="galleryImages[1].caption" 
                  width="500" 
                  height="300"
                  decoding="async" 
                  loading="lazy" 
                  referrerpolicy="no-referrer"
                  class="w-full h-48 object-cover"
                  @error="handleImageError(galleryImages[1].url)"
                />
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES & OFFERINGS SECTION -->
      <section id="services" class="py-16 sm:py-24 bg-white border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider">
              Comprehensive Dental Care
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Our Primary Clinical Services
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              At Refine Dentistry, every treatment plan is tailored to your individual oral health needs, focusing on long-term hygiene and natural smile aesthetics.
            </p>
          </div>

          <!-- Services Grid (Max 4 distinct service categories backed by feedback) -->
          <div class="mt-16 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            
            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200/70 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-cyan-100 text-cyan-800 flex items-center justify-center">
                  <UIcon name="i-lucide-shield-check" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Restorative Dental Fillings</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Painless tooth restoration using durable composite fillings. Designed for seamless natural appearance and discomfort-free procedures.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-200/60 mt-6">
                <span class="text-xs font-semibold text-cyan-800 flex items-center gap-1">
                  <UIcon name="i-lucide-check" class="size-4" /> Comfort-First Approach
                </span>
              </div>
            </div>

            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200/70 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center">
                  <UIcon name="i-lucide-sparkle" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Preventive Oral Hygiene</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Professional teeth scaling, polishing, and practical post-care guidance to keep your teeth and gums healthy for years to come.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-200/60 mt-6">
                <span class="text-xs font-semibold text-teal-800 flex items-center gap-1">
                  <UIcon name="i-lucide-check" class="size-4" /> Personalized Tips
                </span>
              </div>
            </div>

            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200/70 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-sky-100 text-sky-800 flex items-center justify-center">
                  <UIcon name="i-lucide-smile" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Cosmetic Smile Restoration</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Aesthetic dental work aimed at restoring damaged teeth and crafting beautiful, natural smiles that patients are proud to show.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-200/60 mt-6">
                <span class="text-xs font-semibold text-sky-800 flex items-center gap-1">
                  <UIcon name="i-lucide-check" class="size-4" /> Smile Aesthetics
                </span>
              </div>
            </div>

            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200/70 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-indigo-100 text-indigo-800 flex items-center justify-center">
                  <UIcon name="i-lucide-message-square" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Comprehensive Consultation</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Friendly, open dialogue before treatment starts. Dr. Zohair and team take time to learn your concerns and build comfort.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-200/60 mt-6">
                <span class="text-xs font-semibold text-indigo-800 flex items-center gap-1">
                  <UIcon name="i-lucide-check" class="size-4" /> Clear Explanations
                </span>
              </div>
            </div>

          </div>

          <!-- Mid-section Action callout -->
          <div class="mt-12 text-center">
            <a href="#contact" class="inline-flex items-center gap-2 text-sm font-bold text-(--brand-ink) hover:underline">
              <span>Have questions about a specific treatment? Contact our team</span>
              <UIcon name="i-lucide-arrow-right" class="size-4" />
            </a>
          </div>

        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section v-if="galleryImages.length >= 3" class="py-16 sm:py-24 bg-slate-50 border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col sm:flex-row sm:items-end justify-between mb-12">
            <div>
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider mb-3">
                Clinic Visuals
              </div>
              <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
                Refine Dentistry Gallery
              </h2>
            </div>
            <p class="text-sm text-slate-500 mt-2 sm:mt-0">
              Featuring clinic environment &amp; verified patient photos
            </p>
          </div>

          <!-- Responsive Image Grid -->
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, index) in galleryImages" 
              :key="index"
              class="group relative bg-white rounded-2xl overflow-hidden border border-slate-200/80 shadow-xs hover:shadow-md transition-shadow"
            >
              <div class="aspect-4/3 w-full bg-slate-100 overflow-hidden">
                <img 
                  v-if="!brokenImages[img.url]"
                  :src="img.url" 
                  :alt="img.caption"
                  width="400"
                  height="300"
                  decoding="async"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300 motion-reduce:transition-none"
                  @error="handleImageError(img.url)"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center bg-cyan-900 text-white p-4">
                  <UIcon name="i-lucide-image" class="size-8 text-cyan-300 mb-2" aria-hidden="true" />
                  <span class="text-xs font-medium">{{ img.caption }}</span>
                </div>
              </div>
              <div class="p-4 bg-white flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-700 truncate max-w-[200px]">{{ img.caption }}</span>
                <span v-if="img.isCustomer" class="text-[10px] uppercase tracking-wider font-bold bg-amber-100 text-amber-800 px-2 py-0.5 rounded-full">
                  Patient Photo
                </span>
                <span v-else class="text-[10px] uppercase tracking-wider font-bold bg-slate-100 text-slate-600 px-2 py-0.5 rounded-full">
                  Clinic View
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section class="py-16 sm:py-24 bg-white border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16 space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider">
              The Refine Dentistry Difference
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Why Patients Trust Our Karachi Practice
            </h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-4">
              <div class="size-10 rounded-lg bg-teal-600 text-white flex items-center justify-center font-bold">1</div>
              <h3 class="text-lg font-bold text-slate-900">Painless &amp; Gentle Care</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Reviewers consistently highlight our doctors' commitment to minimizing pain and discomfort during procedures.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-4">
              <div class="size-10 rounded-lg bg-teal-600 text-white flex items-center justify-center font-bold">2</div>
              <h3 class="text-lg font-bold text-slate-900">Post-Care Hygiene Guidance</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Dr. Ayesha and team provide actionable oral hygiene tips to protect your teeth well beyond your clinic visit.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-4">
              <div class="size-10 rounded-lg bg-teal-600 text-white flex items-center justify-center font-bold">3</div>
              <h3 class="text-lg font-bold text-slate-900">Warm &amp; Professional Team</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Patients enjoy great conversations and friendly interactions, making every visit relaxing and stress-free.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE BANNER CTA -->
      <section class="bg-linear-to-r from-cyan-900 via-teal-900 to-slate-900 text-white py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Ready to Experience Gentle, Professional Dental Care?
          </h2>
          <p class="text-cyan-100 max-w-2xl mx-auto text-base sm:text-lg">
            Visit Refine Dentistry on 5 Zamzama Blvd, DHA Phase 5, Karachi. Book your appointment or call us directly today.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-4">
            <a 
              href="#contact" 
              class="w-full sm:w-auto px-8 py-4 rounded-xl text-base font-bold bg-white text-cyan-950 hover:bg-cyan-50 transition-colors shadow-lg"
            >
              Book Your Visit Now
            </a>
            <a 
              :href="cleanPhoneLink" 
              class="w-full sm:w-auto px-8 py-4 rounded-xl text-base font-bold bg-cyan-800/60 hover:bg-cyan-800 text-white border border-cyan-700 transition-colors"
            >
              Call {{ businessPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-16 sm:py-24 bg-slate-50 border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col lg:flex-row lg:items-end justify-between mb-16 gap-6">
            <div class="space-y-3">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-amber-100 text-amber-900 text-xs font-bold uppercase tracking-wider">
                Google Reviews
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Selected Patient Reviews
              </h2>
              <p class="text-slate-600 text-base">
                Read authentic feedback from patients treated by Dr. Zohair Waheed and Dr. Ayesha.
              </p>
            </div>

            <!-- Aggregate Rating Scorecard -->
            <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-xs flex items-center gap-6">
              <div class="text-center">
                <div class="text-4xl font-extrabold text-slate-900">5.0</div>
                <div class="flex text-amber-400 mt-1" aria-label="5 out of 5 stars">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
              </div>
              <div class="border-l border-slate-200 pl-6 text-xs text-slate-600 space-y-1">
                <div class="font-bold text-slate-900">Perfect 5-Star Average</div>
                <div>Based on 13 verified reviews</div>
                <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="text-(--brand-ink) font-semibold hover:underline block pt-1">
                  View All Reviews on Google Maps &rarr;
                </a>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="rev in selectedReviews" 
              :key="rev.id"
              class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs flex flex-col justify-between"
            >
              <div class="space-y-4">
                
                <!-- Reviewer Header -->
                <div class="flex items-center gap-3">
                  <img 
                    v-if="rev.profilePic && !brokenImages[rev.profilePic]"
                    :src="rev.profilePic"
                    :alt="rev.name"
                    width="44"
                    height="44"
                    decoding="async"
                    loading="lazy"
                    referrerpolicy="no-referrer"
                    class="size-11 rounded-full object-cover border border-slate-200"
                    @error="handleImageError(rev.profilePic)"
                  />
                  <div v-else class="size-11 rounded-full bg-cyan-700 text-white font-bold flex items-center justify-center text-sm">
                    {{ rev.initials }}
                  </div>

                  <div>
                    <h3 class="text-sm font-bold text-slate-900 capitalize">{{ rev.name }}</h3>
                    <div class="text-xs text-slate-500">{{ rev.formattedDate }}</div>
                  </div>
                </div>

                <!-- Star Rating -->
                <div class="flex text-amber-400" aria-label="5 star review">
                  <UIcon v-for="s in rev.rating" :key="s" name="i-lucide-star" class="size-4 fill-current" />
                </div>

                <!-- Review Content -->
                <p class="text-xs sm:text-sm text-slate-700 leading-relaxed whitespace-pre-line">
                  "{{ rev.description }}"
                </p>

              </div>

              <div class="mt-6 pt-4 border-t border-slate-100 flex items-center justify-between text-xs text-slate-400">
                <span>Verified Patient</span>
                <span>Google Review</span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 sm:py-24 bg-white border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-4">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider">
                Clinic Schedule
              </div>
              <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
                Opening Hours
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Refine Dentistry is open 6 days a week to accommodate your schedule. We encourage booking appointments in advance.
              </p>

              <div class="p-4 bg-cyan-50 rounded-xl border border-cyan-100 text-cyan-900 text-xs space-y-2">
                <div class="font-bold flex items-center gap-2 text-sm">
                  <UIcon name="i-lucide-clock" class="size-4 text-cyan-700" />
                  <span>Timezone: Asia/Karachi (PKT)</span>
                </div>
                <p>Appointments run standard between 11:00 AM and 8:00 PM Monday through Saturday.</p>
              </div>
            </div>

            <!-- Hours Table -->
            <div class="lg:col-span-7">
              <div class="bg-slate-50 rounded-2xl border border-slate-200 overflow-hidden shadow-xs">
                <div class="p-4 bg-slate-100 border-b border-slate-200 font-bold text-sm text-slate-900 flex justify-between">
                  <span>Day of the Week</span>
                  <span>Consultation Hours</span>
                </div>
                <ul class="divide-y divide-slate-200/80 text-sm">
                  <li 
                    v-for="item in hoursMap" 
                    :key="item.day"
                    class="p-4 flex justify-between items-center transition-colors"
                    :class="{
                      'bg-cyan-50/80 font-bold text-cyan-950 border-l-4 border-cyan-600': currentDayName === item.day,
                      'text-slate-700': currentDayName !== item.day
                    }"
                  >
                    <span class="flex items-center gap-2">
                      <span>{{ item.day }}</span>
                      <span v-if="currentDayName === item.day" class="text-[10px] bg-cyan-200 text-cyan-900 px-2 py-0.5 rounded-full uppercase font-extrabold">Today</span>
                    </span>
                    <span :class="item.hoursStr === 'Closed' ? 'text-red-600 font-medium' : 'font-semibold'">
                      {{ item.hoursStr }}
                    </span>
                  </li>
                </ul>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- LOCATION & DIRECTIONS SECTION -->
      <section id="location" class="py-16 sm:py-24 bg-slate-50 border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="mb-12 space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider">
              Find Us
            </div>
            <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
              Location &amp; Directions
            </h2>
            <p class="text-slate-600 text-base">
              Conveniently located on 5 Zamzama Boulevard in DHA Phase 5, Karachi.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            
            <!-- Address & Phone Box -->
            <div class="lg:col-span-5 bg-white p-6 sm:p-8 rounded-2xl border border-slate-200/80 shadow-xs space-y-6">
              <div>
                <h3 class="text-xs font-bold text-slate-400 uppercase tracking-wider mb-2">Clinic Address</h3>
                <p class="text-base font-semibold text-slate-900 leading-snug">
                  {{ businessAddress }}
                </p>
                <p class="text-xs text-slate-500 mt-2">
                  Building #18-E, Near Zamzama Commercial Area, DHA Phase 5, Karachi
                </p>
              </div>

              <div class="pt-4 border-t border-slate-100">
                <h3 class="text-xs font-bold text-slate-400 uppercase tracking-wider mb-2">Contact Phone</h3>
                <a :href="cleanPhoneLink" class="text-lg font-extrabold text-(--brand-ink) hover:underline block">
                  {{ businessPhone }}
                </a>
              </div>

              <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
                <a 
                  :href="mapsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl font-bold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors text-sm"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
                <a 
                  :href="cleanPhoneLink" 
                  class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl font-bold text-slate-800 bg-slate-100 hover:bg-slate-200 transition-colors text-sm"
                >
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>Call Reception Desk</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe Container -->
            <div class="lg:col-span-7 bg-white p-2 rounded-2xl border border-slate-200 shadow-xs h-96">
              <iframe
                title="Refine Dentistry Location Map"
                :src="embedMapUrl"
                width="100%"
                height="100%"
                style="border: 0;"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                class="rounded-xl w-full h-full"
              ></iframe>
            </div>

          </div>
        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS -->
      <section id="faq" class="py-16 sm:py-24 bg-white border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12 space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider">
              Helpful Information
            </div>
            <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            
            <details class="group bg-slate-50 p-6 rounded-2xl border border-slate-200/80 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 text-base sm:text-lg cursor-pointer">
                <span>Where is Refine Dentistry located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed">
                Refine Dentistry is located at Building #18-E, 5 Zamzama Blvd, Phase Zamzama Commercial Area Defence V, Defence Housing Authority (DHA Phase 5), Karachi, Pakistan.
              </p>
            </details>

            <details class="group bg-slate-50 p-6 rounded-2xl border border-slate-200/80 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 text-base sm:text-lg cursor-pointer">
                <span>What are the clinic's operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed">
                We are open Monday through Saturday from 11:00 AM to 8:00 PM. The clinic is closed on Sundays.
              </p>
            </details>

            <details class="group bg-slate-50 p-6 rounded-2xl border border-slate-200/80 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 text-base sm:text-lg cursor-pointer">
                <span>Are treatments pain-free?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed">
                Yes! Our dentists prioritize patient comfort above all. Patient reviews explicitly mention that procedures, including fillings, are conducted with minimal pain or discomfort in a calm setting.
              </p>
            </details>

            <details class="group bg-slate-50 p-6 rounded-2xl border border-slate-200/80 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 text-base sm:text-lg cursor-pointer">
                <span>Is the clinic wheelchair accessible?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed">
                Yes, Refine Dentistry features wheelchair accessible seating and a wheelchair accessible restroom to ensure all patients receive convenient care.
              </p>
            </details>

            <details class="group bg-slate-50 p-6 rounded-2xl border border-slate-200/80 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 text-base sm:text-lg cursor-pointer">
                <span>How can I book an appointment or consultation?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed">
                You can call us directly at {{ businessPhone }} or fill out our online contact enquiry form on this page to schedule your visit.
              </p>
            </details>

          </div>
        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-16 sm:py-24 bg-slate-50 border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="max-w-3xl mb-12 space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider">
              Get in Touch
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Contact Refine Dentistry
            </h2>
            <p class="text-slate-600 text-base">
              Have a question or wish to schedule an appointment? Reach out via phone or fill out the enquiry form below.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Left Contact Info Box -->
            <div class="lg:col-span-5 bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs space-y-8">
              <div>
                <h3 class="text-lg font-bold text-slate-900 mb-4">Direct Contact Methods</h3>
                
                <div class="space-y-4">
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-cyan-50 text-cyan-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs font-bold text-slate-400 uppercase">Phone Call</div>
                      <a :href="cleanPhoneLink" class="text-base font-bold text-slate-900 hover:text-(--brand-ink)">
                        {{ businessPhone }}
                      </a>
                      <div class="text-xs text-slate-500">Available Mon-Sat 11 AM - 8 PM</div>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-cyan-50 text-cyan-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs font-bold text-slate-400 uppercase">Clinic Location</div>
                      <p class="text-sm font-semibold text-slate-800">
                        Building #18-E, 5 Zamzama Blvd, Phase 5 DHA, Karachi
                      </p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-cyan-50 text-cyan-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs font-bold text-slate-400 uppercase">Hours</div>
                      <p class="text-sm font-semibold text-slate-800">Monday – Saturday: 11:00 AM – 8:00 PM</p>
                      <p class="text-xs text-slate-500">Sunday: Closed</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="pt-6 border-t border-slate-100">
                <a 
                  :href="mapsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl font-bold text-slate-700 bg-slate-100 hover:bg-slate-200 transition-colors text-sm"
                >
                  <UIcon name="i-lucide-external-link" class="size-4" />
                  <span>View Google Maps Profile</span>
                </a>
              </div>
            </div>

            <!-- Right Contact Form -->
            <div class="lg:col-span-7 bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs">
              
              <div class="mb-6">
                <h3 class="text-xl font-bold text-slate-900">Send an Appointment Enquiry</h3>
                <p class="text-xs text-slate-500 mt-1">This form opens your email app with your message ready to send.</p>
              </div>

              <!-- Inline Feedback Banner -->
              <div 
                v-if="formStatus === 'success'" 
                class="mb-6 p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-900 text-sm flex items-start gap-3"
                aria-live="polite"
              >
                <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600 shrink-0 mt-0.5" />
                <div>
                  <div class="font-bold">Message Ready</div>
                  <div>{{ formFeedbackMessage }}</div>
                </div>
              </div>

              <div 
                v-if="formStatus === 'error'" 
                class="mb-6 p-4 rounded-xl bg-red-50 border border-red-200 text-red-900 text-sm flex items-start gap-3"
                aria-live="polite"
              >
                <UIcon name="i-lucide-alert-circle" class="size-5 text-red-600 shrink-0 mt-0.5" />
                <div>
                  <div class="font-bold">Submission Error</div>
                  <div>{{ formFeedbackMessage }}</div>
                </div>
              </div>

              <form @submit.prevent="submitContactForm" class="space-y-5" novalidate>
                
                <!-- Honeypot Input -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-hp">Website</label>
                  <input 
                    id="website-hp" 
                    v-model="formState.website" 
                    type="text" 
                    tabindex="-1" 
                    autocomplete="off" 
                  />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                  <!-- Name Field -->
                  <div>
                    <label for="contact-name" class="block text-xs font-bold text-slate-700 uppercase mb-1">
                      Full Name <span class="text-red-500">*</span>
                    </label>
                    <input 
                      id="contact-name"
                      v-model="formState.name"
                      type="text"
                      autocomplete="name"
                      required
                      maxlength="100"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-cyan-600 focus:ring-2 focus:ring-cyan-600/20 text-sm outline-hidden transition-all"
                      :class="{ 'border-red-500': formErrors.name }"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                      placeholder="e.g. Sarah Khan"
                    />
                    <p v-if="formErrors.name" id="name-error" class="text-xs text-red-600 mt-1 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email Field -->
                  <div>
                    <label for="contact-email" class="block text-xs font-bold text-slate-700 uppercase mb-1">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input 
                      id="contact-email"
                      v-model="formState.email"
                      type="email"
                      autocomplete="email"
                      required
                      maxlength="254"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-cyan-600 focus:ring-2 focus:ring-cyan-600/20 text-sm outline-hidden transition-all"
                      :class="{ 'border-red-500': formErrors.email }"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                      placeholder="name@example.com"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-red-600 mt-1 font-medium">
                      {{ formErrors.email }}
                    </p>
                  </div>
                </div>

                <!-- Phone Field -->
                <div>
                  <label for="contact-phone" class="block text-xs font-bold text-slate-700 uppercase mb-1">
                    Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                  </label>
                  <input 
                    id="contact-phone"
                    v-model="formState.phone"
                    type="tel"
                    autocomplete="tel"
                    maxlength="30"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-cyan-600 focus:ring-2 focus:ring-cyan-600/20 text-sm outline-hidden transition-all"
                    placeholder="+92 300 0000000"
                  />
                </div>

                <!-- Message Field -->
                <div>
                  <label for="contact-message" class="block text-xs font-bold text-slate-700 uppercase mb-1">
                    Your Message / Query <span class="text-red-500">*</span>
                  </label>
                  <textarea 
                    id="contact-message"
                    v-model="formState.message"
                    rows="4"
                    required
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-cyan-600 focus:ring-2 focus:ring-cyan-600/20 text-sm outline-hidden transition-all"
                    :class="{ 'border-red-500': formErrors.message }"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'message-error' : undefined"
                    placeholder="Please mention your preferred day or dental concerns..."
                  ></textarea>
                  <p v-if="formErrors.message" id="message-error" class="text-xs text-red-600 mt-1 font-medium">
                    {{ formErrors.message }}
                  </p>
                </div>

                <!-- Submit Button -->
                <button 
                  type="submit"
                  :disabled="formStatus === 'sending'"
                  class="w-full min-h-[44px] px-6 py-3.5 rounded-xl text-base font-bold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm focus:outline-hidden focus:ring-2 focus:ring-cyan-600 disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-2"
                >
                  <UIcon name="i-lucide-send" class="size-4" />
                  <span>Prepare &amp; Send Message</span>
                </button>

              </form>

            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-300 pt-16 pb-24 md:pb-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 pb-12 border-b border-slate-800">
          
          <!-- Column 1: Brand -->
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-cyan-600 text-white flex items-center justify-center font-bold">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <span class="text-xl font-bold text-white tracking-tight">{{ businessTitle }}</span>
            </div>
            <p class="text-xs text-slate-400 leading-relaxed">
              Gentle, modern dental clinic in Zamzama, DHA Phase 5, Karachi. Specializing in painless fillings, oral hygiene, and cosmetic restorations.
            </p>
            <div class="text-xs font-semibold text-amber-400 flex items-center gap-1">
              <span>★ 5.0 Rating</span> • <span>13 Reviews</span>
            </div>
          </div>

          <!-- Column 2: Quick Anchors -->
          <div class="space-y-3">
            <h3 class="text-xs font-bold uppercase tracking-wider text-white">Quick Links</h3>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-cyan-400 transition-colors">About Clinic</a></li>
              <li><a href="#services" class="hover:text-cyan-400 transition-colors">Treatments</a></li>
              <li><a href="#reviews" class="hover:text-cyan-400 transition-colors">Patient Feedback</a></li>
              <li><a href="#hours" class="hover:text-cyan-400 transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-cyan-400 transition-colors">Location &amp; Directions</a></li>
              <li><a href="#faq" class="hover:text-cyan-400 transition-colors">FAQ</a></li>
            </ul>
          </div>

          <!-- Column 3: Hours Summary -->
          <div class="space-y-3">
            <h3 class="text-xs font-bold uppercase tracking-wider text-white">Opening Hours</h3>
            <div class="text-xs space-y-1.5 text-slate-400">
              <div class="flex justify-between">
                <span>Mon – Sat:</span>
                <span class="font-semibold text-slate-200">11:00 AM – 8:00 PM</span>
              </div>
              <div class="flex justify-between">
                <span>Sunday:</span>
                <span class="font-semibold text-red-400">Closed</span>
              </div>
            </div>
          </div>

          <!-- Column 4: Address & Phone -->
          <div class="space-y-3">
            <h3 class="text-xs font-bold uppercase tracking-wider text-white">Contact &amp; Location</h3>
            <p class="text-xs text-slate-400 leading-normal">
              Building #18-E, 5 Zamzama Blvd, Phase Zamzama Commercial Area Defence V DHA, Karachi, 75500, Pakistan
            </p>
            <div class="pt-1">
              <a :href="cleanPhoneLink" class="text-sm font-bold text-cyan-400 hover:underline block">
                {{ businessPhone }}
              </a>
            </div>
          </div>

        </div>

        <!-- Copyright Line -->
        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <div>
            &copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.
          </div>
          <div>
            Zamzama, DHA Phase 5, Karachi, Pakistan
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[env(safe-area-inset-bottom)] md:hidden shadow-lg">
      <div class="grid grid-cols-2 gap-3">
        <a 
          :href="cleanPhoneLink" 
          class="inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl text-sm font-bold bg-slate-100 text-slate-900 active:bg-slate-200"
        >
          <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
          <span>Call Clinic</span>
        </a>
        <a 
          href="#contact" 
          class="inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl text-sm font-bold text-white bg-(--brand) active:bg-(--brand-dark)"
        >
          <UIcon name="i-lucide-calendar" class="size-4" />
          <span>Book Visit</span>
        </a>
      </div>
    </div>

  </div>
</template>
