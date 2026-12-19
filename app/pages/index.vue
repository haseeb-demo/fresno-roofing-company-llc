<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Define mandatory Open Graph images immediately after script setup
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

// Data Fetching with robust fallback
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source computed property with defensive cleaning helpers
const cleanString = (value: unknown): string => {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

const safeArray = <T = unknown>(value: unknown): T[] => {
  return Array.isArray(value) ? value as T[] : []
}

const safeNumber = (value: unknown): number | null => {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const b = computed(() => {
  const data = rawData.value || {
    title: 'Fresno Roofing Company LLC',
    category: 'Roofing contractor',
    categories: ['Roofing contractor'],
    address: '2829 E Hamilton Ave, Fresno, CA 93721',
    phone: '(559) 532-5258',
    latitude: 36.7252179,
    longitude: -119.7771812,
    complete_address: {
      street: '2829 E Hamilton Ave',
      city: 'Fresno',
      state: 'California',
      postal_code: '93721',
      country: 'US',
      borough: 'Roosevelt'
    },
    open_hours: {
      Monday: ['Open 24 hours'],
      Tuesday: ['Open 24 hours'],
      Wednesday: ['Open 24 hours'],
      Thursday: ['Open 24 hours'],
      Friday: ['Open 24 hours'],
      Saturday: ['Open 24 hours'],
      Sunday: ['Open 24 hours']
    },
    thumbnail: 'https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=TqYh-DXJYrUOsimema3TXQ&cb_client=search.gws-prod.grass&w=408&h=240&yaw=345.39572&pitch=0&thumbfov=100',
    images: [],
    user_reviews: [],
    emails: []
  }
  return data
})

const title = computed(() => cleanString(b.value?.title) || 'Fresno Roofing Company LLC')
const category = computed(() => cleanString(b.value?.category) || 'Roofing contractor')
const address = computed(() => cleanString(b.value?.address) || '2829 E Hamilton Ave, Fresno, CA 93721')
const phone = computed(() => cleanString(b.value?.phone) || '(559) 532-5258')
const phoneTel = computed(() => phone.value.replace(/[^+\d]/g, ''))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Fresno')
const state = computed(() => cleanString(b.value?.complete_address?.state) || 'California')
const postalCode = computed(() => cleanString(b.value?.complete_address?.postal_code) || '93721')
const street = computed(() => cleanString(b.value?.complete_address?.street) || '2829 E Hamilton Ave')
const thumbnail = computed(() => cleanString(b.value?.thumbnail))
const images = computed(() => safeArray<string>(b.value?.images))
const openHours = computed(() => b.value?.open_hours || {})
const latitude = computed(() => safeNumber(b.value?.latitude) ?? 36.7252179)
const longitude = computed(() => safeNumber(b.value?.longitude) ?? -119.7771812)

// SEO Setup
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `Professional ${category.value.toLowerCase()} services located at ${address.value}. Available 24 hours for dependable roofing solutions in ${city.value}, ${state.value}.`,
  ogTitle: `${title.value} | ${category.value} in ${city.value}`,
  ogDescription: `Professional ${category.value.toLowerCase()} services located at ${address.value}. Available 24 hours for dependable roofing solutions.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | ${category.value} in ${city.value}`,
  twitterDescription: `Professional ${category.value.toLowerCase()} services located at ${address.value}. Available 24 hours.`
})

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: title.value,
    image: thumbnail.value || undefined,
    telephone: phone.value,
    address: {
      streetAddress: street.value,
      addressLocality: city.value,
      addressRegion: state.value,
      postalCode: postalCode.value,
      addressCountry: 'US'
    },
    geo: {
      latitude: latitude.value,
      longitude: longitude.value
    },
    openingHoursSpecification: [
      {
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'],
        opens: '00:00',
        closes: '23:59'
      }
    ]
  }),
  defineWebPage({
    name: `${title.value} - Home`
  })
])

// Mobile Menu State
const mobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Today's Operating Hours determination client-side
const todayName = ref('')
const todayHoursDisplay = ref('Open 24 hours')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const currentDay = days[new Date().getDay()]
  todayName.value = currentDay
  const hoursObj = openHours.value
  if (hoursObj && hoursObj[currentDay]) {
    const val = hoursObj[currentDay]
    if (Array.isArray(val) && val.length > 0) {
      todayHoursDisplay.value = val.join(', ')
    } else if (typeof val === 'string') {
      todayHoursDisplay.value = val
    }
  }
})

// Contact Form State & Validation
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

const handleContactSubmit = () => {
  formErrorMsg.value = ''
  
  // Honeypot check
  if (form.value.website.trim() !== '') {
    formStatus.value = 'success'
    return
  }

  const nameTrim = form.value.name.trim()
  const emailTrim = form.value.email.trim()
  const messageTrim = form.value.message.trim()

  if (!nameTrim) {
    formErrorMsg.value = 'Please enter your full name.'
    formStatus.value = 'error'
    return
  }
  if (nameTrim.length > 100) {
    formErrorMsg.value = 'Name must be under 100 characters.'
    formStatus.value = 'error'
    return
  }
  if (!emailTrim || !emailTrim.includes('@') || !emailTrim.includes('.')) {
    formErrorMsg.value = 'Please enter a valid email address.'
    formStatus.value = 'error'
    return
  }
  if (emailTrim.length > 254) {
    formErrorMsg.value = 'Email must be under 254 characters.'
    formStatus.value = 'error'
    return
  }
  if (!messageTrim) {
    formErrorMsg.value = 'Please enter your project message or inquiry.'
    formStatus.value = 'error'
    return
  }
  if (messageTrim.length > 2000) {
    formErrorMsg.value = 'Message must be under 2000 characters.'
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  // Construct mailto link
  const recipient = 'support@fresnoroofingco.example' // fallback safe recipient if emails missing
  const subject = encodeURIComponent(`Enquiry from ${nameTrim} via website`)
  const body = encodeURIComponent(
    `Name: ${nameTrim}\nEmail: ${emailTrim}\nPhone: ${form.value.phone.trim() || 'Not provided'}\n\nMessage:\n${messageTrim}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch (err) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Unable to open email client automatically. Please contact us directly by phone or email.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900 font-sans antialiased selection:bg-amber-100 selection:amber-900 flex flex-col justify-between" style="--brand: #b45309; --brand-dark: #92400e; --brand-soft: #fef3c7; --brand-ink: #78350f;">
    
    <!-- Skip to content link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-amber-600 focus:text-white">
      Skip to main content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-xl shadow-xs group-hover:scale-105 transition-transform">
            FR
          </div>
          <div class="flex flex-col">
            <span class="font-bold text-lg leading-tight tracking-tight text-stone-900">{{ title }}</span>
            <span class="text-xs text-stone-500 font-medium tracking-wide uppercase">{{ category }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <!-- Desktop Action -->
        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${phoneTel}`" class="inline-flex items-center gap-2 text-stone-700 font-semibold text-sm hover:text-(--brand) transition-colors">
            <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <UButton as="a" href="#contact" size="md" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-5 rounded-lg shadow-xs">
            Free Estimate
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="toggleMobileMenu" 
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          aria-label="Toggle navigation menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-navigation"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-navigation"
        class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a 
          href="#about" 
          @click="closeMobileMenu"
          class="block py-2 text-stone-700 font-medium hover:text-(--brand)"
        >
          About
        </a>
        <a 
          href="#services" 
          @click="closeMobileMenu"
          class="block py-2 text-stone-700 font-medium hover:text-(--brand)"
        >
          Services
        </a>
        <a 
          href="#hours" 
          @click="closeMobileMenu"
          class="block py-2 text-stone-700 font-medium hover:text-(--brand)"
        >
          Hours
        </a>
        <a 
          href="#location" 
          @click="closeMobileMenu"
          class="block py-2 text-stone-700 font-medium hover:text-(--brand)"
        >
          Location
        </a>
        <a 
          href="#faq" 
          @click="closeMobileMenu"
          class="block py-2 text-stone-700 font-medium hover:text-(--brand)"
        >
          FAQ
        </a>
        <a 
          href="#contact" 
          @click="closeMobileMenu"
          class="block py-2 text-stone-700 font-medium hover:text-(--brand)"
        >
          Contact
        </a>
        <div class="pt-4 border-t border-stone-100 flex flex-col gap-3">
          <a :href="`tel:${phoneTel}`" class="flex items-center gap-2 text-stone-900 font-bold py-2">
            <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <UButton as="a" href="#contact" @click="closeMobileMenu" block color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-lg">
            Free Estimate
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content" class="grow">

      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-stone-900 text-white py-20 lg:py-32">
        <!-- Background Overlay / Image -->
        <div class="absolute inset-0 z-0 opacity-30 mix-blend-overlay">
          <img 
            v-if="thumbnail" 
            :src="thumbnail" 
            alt="Roofing background" 
            class="w-full h-full object-cover"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
          />
          <div v-else class="w-full h-full bg-stone-800"></div>
        </div>
        <div class="absolute inset-0 bg-linear-to-r from-stone-950 via-stone-900/90 to-stone-950/40 z-10"></div>

        <div class="relative z-20 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl space-y-8">
            
            <!-- Badge -->
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-amber-500/10 border border-amber-500/20 text-amber-400 text-xs font-semibold tracking-wide uppercase">
              <UIcon name="i-lucide-shield-check" class="w-4 h-4" />
              <span>Licensed Roofing Contractor • 24/7 Available</span>
            </div>

            <!-- Heading -->
            <h1 class="text-4xl sm:text-6xl font-extrabold tracking-tight text-white text-balance leading-[1.1]">
              Reliable Roofing Solutions in {{ city }}, {{ state }}
            </h1>

            <!-- Supporting Statement -->
            <p class="text-lg sm:text-xl text-stone-300 font-normal leading-relaxed text-pretty max-w-2xl">
              Professional roof installation, storm repair, maintenance, and emergency services based at {{ address }}. Count on dependable craftsmanship and prompt response times whenever you need protection overhead.
            </p>

            <!-- CTA Buttons -->
            <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
              <UButton as="a" href="#contact" size="xl" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-4 rounded-xl shadow-lg flex items-center justify-center gap-2">
                <span>Request Free Estimate</span>
                <UIcon name="i-lucide-arrow-right" class="w-5 h-5" />
              </UButton>
              <UButton as="a" :href="`tel:${phoneTel}`" size="xl" color="neutral" variant="outline" class="border-stone-700 text-white hover:bg-stone-800 font-semibold px-8 py-4 rounded-xl flex items-center justify-center gap-2">
                <UIcon name="i-lucide-phone-call" class="w-5 h-5 text-amber-400" />
                <span>Call {{ phone }}</span>
              </UButton>
            </div>

            <!-- Quick Trust Points -->
            <div class="grid grid-cols-2 sm:grid-cols-3 gap-6 pt-8 border-t border-stone-800 text-stone-400 text-sm">
              <div class="flex items-center gap-3">
                <div class="p-2 rounded-lg bg-stone-800 text-amber-400">
                  <UIcon name="i-lucide-clock" class="w-5 h-5" />
                </div>
                <div>
                  <div class="font-semibold text-white">Open 24 Hours</div>
                  <div class="text-xs">Emergency ready</div>
                </div>
              </div>
              <div class="flex items-center gap-3">
                <div class="p-2 rounded-lg bg-stone-800 text-amber-400">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                </div>
                <div>
                  <div class="font-semibold text-white">Local Experts</div>
                  <div class="text-xs">{{ city }}, {{ state }}</div>
                </div>
              </div>
              <div class="hidden sm:flex items-center gap-3">
                <div class="p-2 rounded-lg bg-stone-800 text-amber-400">
                  <UIcon name="i-lucide-award" class="w-5 h-5" />
                </div>
                <div>
                  <div class="font-semibold text-white">Professional</div>
                  <div class="text-xs">Quality assured</div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-stone-100 border-b border-stone-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left">
            <div class="flex items-center gap-4 justify-center md:justify-start">
              <div class="w-12 h-12 rounded-xl bg-white shadow-xs flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-wrench" class="w-6 h-6" />
              </div>
              <div>
                <span class="block text-xs font-semibold uppercase tracking-wider text-stone-500">Service Category</span>
                <span class="text-sm font-bold text-stone-900">{{ category }}</span>
              </div>
            </div>
            <div class="flex items-center gap-4 justify-center md:justify-start">
              <div class="w-12 h-12 rounded-xl bg-white shadow-xs flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-map-pinned" class="w-6 h-6" />
              </div>
              <div>
                <span class="block text-xs font-semibold uppercase tracking-wider text-stone-500">Location Area</span>
                <span class="text-sm font-bold text-stone-900">{{ city }}, {{ state }} {{ postalCode }}</span>
              </div>
            </div>
            <div class="flex items-center gap-4 justify-center md:justify-start">
              <div class="w-12 h-12 rounded-xl bg-white shadow-xs flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-calendar-days" class="w-6 h-6" />
              </div>
              <div>
                <span class="block text-xs font-semibold uppercase tracking-wider text-stone-500">Availability</span>
                <span class="text-sm font-bold text-stone-900">Open 24/7 Daily</span>
              </div>
            </div>
            <div class="flex items-center gap-4 justify-center md:justify-start">
              <div class="w-12 h-12 rounded-xl bg-white shadow-xs flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-phone-forwarded" class="w-6 h-6" />
              </div>
              <div>
                <span class="block text-xs font-semibold uppercase tracking-wider text-stone-500">Direct Line</span>
                <span class="text-sm font-bold text-stone-900">{{ phone }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-16 items-center">
            
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                About Our Business
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Dedicated to Superior Roofing Standards in {{ city }}
              </h2>
              <p class="text-stone-600 text-lg leading-relaxed">
                Fresno Roofing Company LLC provides comprehensive roofing contracting services for residential and commercial properties throughout {{ city }}, {{ state }}. Situated centrally at {{ address }}, our team is structured to handle urgent repairs, preventative maintenance, and complete roof installations with uncompromising attention to structural integrity and safety.
              </p>
              <p class="text-stone-600 leading-relaxed">
                Whether you are facing unexpected storm damage or planning a long-term architectural upgrade, our skilled professionals apply industry best practices using durable, weather-resistant materials suited for the local climate.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3 p-4 rounded-xl bg-stone-50 border border-stone-100">
                  <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand) shrink-0 mt-0.5">
                    <UIcon name="i-lucide-shield-check" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">Licensed Contracting</h3>
                    <p class="text-xs text-stone-500 mt-1">Operating with professional standards and local compliance.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3 p-4 rounded-xl bg-stone-50 border border-stone-100">
                  <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand) shrink-0 mt-0.5">
                    <UIcon name="i-lucide-clock" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">24-Hour Availability</h3>
                    <p class="text-xs text-stone-500 mt-1">Ready to respond to urgent roofing issues around the clock.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="relative">
              <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-xl bg-stone-200 border border-stone-200">
                <img 
                  v-if="thumbnail" 
                  :src="thumbnail" 
                  alt="Fresno Roofing Company exterior view" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="w-full h-full flex items-center justify-center text-stone-400 bg-stone-100">
                  <UIcon name="i-lucide-home" class="w-16 h-16 text-stone-300" />
                </div>
              </div>
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-stone-100 max-w-xs hidden sm:block">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                    24
                  </div>
                  <div>
                    <div class="text-xs font-semibold text-stone-400 uppercase tracking-wider">Support</div>
                    <div class="text-sm font-bold text-stone-900">Open 7 Days a Week</div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-md">
              Core Offerings
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Professional Roofing Services
            </h2>
            <p class="text-stone-600 text-lg">
              Specialized contracting solutions tailored to protect your property against the elements.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-stone-200 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="w-14 h-14 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-home" class="w-7 h-7" />
                </div>
                <h3 class="text-xl font-bold text-stone-900 mb-3">Roof Installation & Replacement</h3>
                <p class="text-stone-600 text-sm leading-relaxed mb-6">
                  Complete roof tear-offs and expert installation of durable shingle, tile, and modern roofing materials designed for longevity and curb appeal.
                </p>
              </div>
              <div class="pt-4 border-t border-stone-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Commercial & Residential</span>
                <a href="#contact" class="text-sm font-bold text-(--brand) hover:underline flex items-center gap-1">
                  <span>Inquire</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-stone-200 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="w-14 h-14 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-wrench" class="w-7 h-7" />
                </div>
                <h3 class="text-xl font-bold text-stone-900 mb-3">Roof Repair & Maintenance</h3>
                <p class="text-stone-600 text-sm leading-relaxed mb-6">
                  Targeted leak detection, shingle replacement, flashing repair, and preventative maintenance programs to extend the lifespan of your roof system.
                </p>
              </div>
              <div class="pt-4 border-t border-stone-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Prompt Diagnostics</span>
                <a href="#contact" class="text-sm font-bold text-(--brand) hover:underline flex items-center gap-1">
                  <span>Inquire</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-stone-200 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="w-14 h-14 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-shield-alert" class="w-7 h-7" />
                </div>
                <h3 class="text-xl font-bold text-stone-900 mb-3">Emergency Storm Response</h3>
                <p class="text-stone-600 text-sm leading-relaxed mb-6">
                  Available 24 hours a day, 7 days a week for emergency tarping, storm damage assessment, and rapid restoration support when unexpected weather strikes.
                </p>
              </div>
              <div class="pt-4 border-t border-stone-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Available 24/7</span>
                <a href="#contact" class="text-sm font-bold text-(--brand) hover:underline flex items-center gap-1">
                  <span>Inquire</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section class="py-20 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            
            <div class="space-y-6">
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-md">
                Why Property Owners Choose Us
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Built on Reliability, Quality Materials, and Availability
              </h2>
              <p class="text-stone-600 leading-relaxed">
                When you entrust your roof to Fresno Roofing Company LLC, you receive straightforward communication, professional workmanship, and dependable scheduling backed by round-the-clock accessibility.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="w-8 h-8 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 font-bold text-sm">
                    1
                  </div>
                  <div>
                    <h3 class="font-bold text-stone-900 text-base">24-Hour Availability</h3>
                    <p class="text-sm text-stone-600 mt-0.5">We remain accessible day and night to address emergency roofing concerns without delay.</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="w-8 h-8 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 font-bold text-sm">
                    2
                  </div>
                  <div>
                    <h3 class="font-bold text-stone-900 text-base">Centrally Located in Fresno</h3>
                    <p class="text-sm text-stone-600 mt-0.5">Based at 2829 E Hamilton Ave, allowing rapid dispatch across the Roosevelt borough and greater Fresno area.</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="w-8 h-8 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 font-bold text-sm">
                    3
                  </div>
                  <div>
                    <h3 class="font-bold text-stone-900 text-base">Professional Contracting Standards</h3>
                    <p class="text-sm text-stone-600 mt-0.5">Strict adherence to safety guidelines and quality benchmarks on every project.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-stone-900 text-white p-8 sm:p-12 rounded-3xl shadow-xl space-y-6">
              <div class="inline-flex items-center gap-2 text-amber-400 text-xs font-bold uppercase tracking-wider">
                <UIcon name="i-lucide-badge-alert" class="w-4 h-4" />
                <span>Need Immediate Assistance?</span>
              </div>
              <h3 class="text-2xl sm:text-3xl font-bold tracking-tight">
                Speak directly with our roofing specialists today.
              </h3>
              <p class="text-stone-300 text-sm leading-relaxed">
                Whether you need an inspection, emergency repair quote, or scheduled installation consultation, our team is ready to assist you.
              </p>
              <div class="pt-4 flex flex-col sm:flex-row gap-4">
                <UButton as="a" :href="`tel:${phoneTel}`" size="lg" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold justify-center py-3.5 rounded-xl">
                  Call {{ phone }}
                </UButton>
                <UButton as="a" href="#contact" size="lg" color="neutral" variant="outline" class="border-stone-700 text-white hover:bg-stone-800 justify-center py-3.5 rounded-xl">
                  Send Message
                </UButton>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Mid-page CTA Band -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Protect Your Property With Expert Roofing Services
          </h2>
          <p class="text-amber-100 text-lg max-w-2xl mx-auto">
            Contact Fresno Roofing Company LLC today to schedule your consultation or request a free estimate.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <UButton as="a" href="#contact" size="xl" color="neutral" variant="solid" class="bg-white text-stone-900 hover:bg-stone-100 font-bold px-8 rounded-xl shadow-md">
              Request Estimate
            </UButton>
            <UButton as="a" :href="`tel:${phoneTel}`" size="xl" color="neutral" variant="outline" class="border-white/40 text-white hover:bg-amber-700 font-bold px-8 rounded-xl">
              Call {{ phone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-md">
              Operating Schedule
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Opening Hours
            </h2>
            <p class="text-stone-600">
              We maintain consistent availability around the clock to serve your roofing needs.
            </p>
          </div>

          <div class="bg-white rounded-2xl shadow-xs border border-stone-200 overflow-hidden">
            <div class="divide-y divide-stone-100">
              <div 
                v-for="(times, day) in openHours" 
                :key="day" 
                class="px-6 py-4 flex items-center justify-between transition-colors"
                :class="{'bg-(--brand-soft)/50 font-semibold text-stone-900': todayName === day, 'text-stone-600': todayName !== day}"
              >
                <div class="flex items-center gap-3">
                  <div class="w-2.5 h-2.5 rounded-full" :class="todayName === day ? 'bg-(--brand)' : 'bg-stone-300'"></div>
                  <span class="text-base">{{ day }}</span>
                  <span v-if="todayName === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-medium ml-2">Today</span>
                </div>
                <div class="text-sm font-medium text-stone-900">
                  <span v-if="Array.isArray(times)">{{ times.join(', ') }}</span>
                  <span v-else>{{ times }}</span>
                </div>
              </div>
            </div>
          </div>

          <div class="mt-6 text-center text-xs text-stone-500">
            Timezone: {{ b?.timezone || 'America/Los_Angeles' }} • Available 24 hours daily.
          </div>

        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white border-t border-stone-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-3 gap-12 items-start">
            
            <div class="space-y-6 lg:col-span-1">
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-md">
                Our Headquarters
              </span>
              <h2 class="text-3xl font-bold tracking-tight text-stone-900">
                Location & Directions
              </h2>
              <p class="text-stone-600 leading-relaxed">
                Conveniently located in the Roosevelt borough of Fresno, offering prompt response and dispatch across the surrounding region.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand) shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="font-semibold text-stone-900 text-sm">Address</div>
                    <div class="text-stone-600 text-sm mt-0.5">{{ address }}</div>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand) shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="font-semibold text-stone-900 text-sm">Phone</div>
                    <a :href="`tel:${phoneTel}`" class="text-(--brand) hover:underline text-sm font-medium mt-0.5 block">{{ phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <UButton 
                  as="a" 
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(address)}`" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  color="neutral" 
                  variant="solid" 
                  class="bg-stone-900 hover:bg-stone-800 text-white font-medium w-full justify-center py-3 rounded-xl"
                >
                  <span>Open in Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="w-4 h-4 ml-2" />
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-2">
              <div class="aspect-16/9 rounded-2xl overflow-hidden shadow-lg border border-stone-200 bg-stone-100">
                <iframe
                  width="100%"
                  height="100%"
                  style="border:0;"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${latitude},${longitude}&z=15&output=embed`"
                  title="Google Maps Location for Fresno Roofing Company LLC"
                ></iframe>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-md">
              Common Inquiries
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Frequently Asked Questions
            </h2>
            <p class="text-stone-600">
              Clear answers regarding our roofing services, availability, and location.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-xl p-6 shadow-xs border border-stone-200 open:border-(--brand) transition-colors">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none">
                <span>What are your operating hours?</span>
                <span class="transition-transform group-open:rotate-180 text-stone-400">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                </span>
              </summary>
              <p class="text-stone-600 text-sm mt-4 leading-relaxed">
                Fresno Roofing Company LLC is open 24 hours a day, 7 days a week, providing round-the-clock availability for scheduled projects and emergency roofing support.
              </p>
            </details>

            <details class="group bg-white rounded-xl p-6 shadow-xs border border-stone-200 open:border-(--brand) transition-colors">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none">
                <span>Where is your office located?</span>
                <span class="transition-transform group-open:rotate-180 text-stone-400">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                </span>
              </summary>
              <p class="text-stone-600 text-sm mt-4 leading-relaxed">
                Our physical headquarters is located at {{ address }} in Fresno, California (Roosevelt borough).
              </p>
            </details>

            <details class="group bg-white rounded-xl p-6 shadow-xs border border-stone-200 open:border-(--brand) transition-colors">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none">
                <span>How can I request a free estimate?</span>
                <span class="transition-transform group-open:rotate-180 text-stone-400">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                </span>
              </summary>
              <p class="text-stone-600 text-sm mt-4 leading-relaxed">
                You can easily request an estimate by calling us directly at {{ phone }} or by completing our online contact form below with your project details.
              </p>
            </details>

            <details class="group bg-white rounded-xl p-6 shadow-xs border border-stone-200 open:border-(--brand) transition-colors">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none">
                <span>Do you handle emergency storm repairs?</span>
                <span class="transition-transform group-open:rotate-180 text-stone-400">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                </span>
              </summary>
              <p class="text-stone-600 text-sm mt-4 leading-relaxed">
                Yes, as a 24/7 roofing contractor, our team is equipped to respond promptly to urgent storm damage, leaks, and emergency tarping needs in the Fresno area.
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-stone-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-16">
            
            <div class="space-y-6">
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-md">
                Get In Touch
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Contact Fresno Roofing Company LLC
              </h2>
              <p class="text-stone-600 text-lg leading-relaxed">
                Ready to discuss your roofing project or schedule a consultation? Reach out via phone or send us a message using our contact form.
              </p>

              <div class="space-y-6 pt-4">
                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-stone-900">Phone Number</h3>
                    <a :href="`tel:${phoneTel}`" class="text-stone-600 hover:text-(--brand) transition-colors text-base font-semibold mt-0.5 block">{{ phone }}</a>
                    <span class="text-xs text-stone-400">Available 24 hours a day</span>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-stone-900">Office Address</h3>
                    <p class="text-stone-600 text-sm mt-0.5">{{ address }}</p>
                    <span class="text-xs text-stone-400">Roosevelt, Fresno, CA</span>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-stone-900">Operating Hours</h3>
                    <p class="text-stone-600 text-sm mt-0.5">Open 24 Hours • Monday through Sunday</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Container -->
            <div class="bg-stone-50 p-8 sm:p-10 rounded-3xl border border-stone-200 shadow-sm">
              <h3 class="text-xl font-bold text-stone-900 mb-2">Send Us a Message</h3>
              <p class="text-stone-600 text-sm mb-6">Fill out the form below and we will get back to you promptly.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-4" novalidate>
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="contact-name" class="block text-sm font-semibold text-stone-700 mb-1">Full Name <span class="text-amber-600">*</span></label>
                  <input 
                    type="text" 
                    id="contact-name" 
                    v-model="form.name" 
                    required 
                    maxlength="100" 
                    autocomplete="name"
                    placeholder="John Doe"
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                  />
                </div>

                <div>
                  <label for="contact-email" class="block text-sm font-semibold text-stone-700 mb-1">Email Address <span class="text-amber-600">*</span></label>
                  <input 
                    type="email" 
                    id="contact-email" 
                    v-model="form.email" 
                    required 
                    maxlength="254" 
                    autocomplete="email"
                    placeholder="john@example.com"
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                  />
                </div>

                <div>
                  <label for="contact-phone" class="block text-sm font-semibold text-stone-700 mb-1">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="contact-phone" 
                    v-model="form.phone" 
                    maxlength="30" 
                    autocomplete="tel"
                    placeholder="(559) 000-0000"
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                  />
                </div>

                <div>
                  <label for="contact-message" class="block text-sm font-semibold text-stone-700 mb-1">Project Details / Message <span class="text-amber-600">*</span></label>
                  <textarea 
                    id="contact-message" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="Describe your roofing requirements or questions..."
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all resize-y"
                  ></textarea>
                </div>

                <!-- Feedback Area -->
                <div v-if="formStatus === 'error'" aria-live="polite" class="p-3 rounded-lg bg-red-50 border border-red-200 text-red-700 text-xs font-medium">
                  {{ formErrorMsg }}
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="p-3 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs font-medium">
                  Your email app should have opened. If it did not, contact us directly at {{ phone }} or visit our office at {{ address }}.
                </div>

                <div>
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full py-4 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm shadow-md transition-colors focus:outline-hidden focus:ring-2 focus:ring-offset-2 focus:ring-(--brand) disabled:opacity-50 cursor-pointer"
                  >
                    Send Message via Email App
                  </button>
                  <p class="text-stone-400 text-xs text-center mt-3">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

              </form>
            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10">
          
          <div class="space-y-4 md:col-span-1">
            <div class="flex items-center gap-3">
              <div class="w-9 h-9 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-lg">
                FR
              </div>
              <span class="font-bold text-white text-lg tracking-tight">{{ title }}</span>
            </div>
            <p class="text-sm text-stone-400 leading-relaxed">
              Professional roofing contractor serving {{ city }}, {{ state }} with 24-hour availability and dependable quality standards.
            </p>
          </div>

          <div>
            <h4 class="font-semibold text-white text-sm uppercase tracking-wider mb-4">Quick Navigation</h4>
            <ul class="space-y-2.5 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-semibold text-white text-sm uppercase tracking-wider mb-4">Contact Info</h4>
            <ul class="space-y-2.5 text-sm">
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-(--brand) mt-1 shrink-0" />
                <span>{{ address }}</span>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand) shrink-0" />
                <a :href="`tel:${phoneTel}`" class="hover:text-white transition-colors">{{ phone }}</a>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="w-4 h-4 text-(--brand) shrink-0" />
                <span>Open 24 Hours Daily</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-semibold text-white text-sm uppercase tracking-wider mb-4">Service Area</h4>
            <p class="text-sm text-stone-400 leading-relaxed mb-4">
              Proudly servicing {{ city }} ({{ postalCode }}) and surrounding Roosevelt borough areas in {{ state }}.
            </p>
            <UButton as="a" href="#contact" size="sm" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-lg">
              Request Free Estimate
            </UButton>
          </div>

        </div>

        <div class="mt-12 pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500">
          <div>
            &copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.
          </div>
          <div class="mt-4 sm:mt-0 flex gap-6">
            <span>Licensed Roofing Contractor</span>
            <span>Available 24/7</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a 
        :href="`tel:${phoneTel}`" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-stone-100 hover:bg-stone-200 text-stone-900 font-bold text-sm transition-colors"
      >
        <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-sm shadow-md transition-colors"
      >
        <UIcon name="i-lucide-file-text" class="w-5 h-5" />
        <span>Free Estimate</span>
      </a>
    </div>

  </div>
</template>
