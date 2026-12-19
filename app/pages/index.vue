<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * ARCHETYPE ANALYSIS:
 * Business: Fresno Roofing Company LLC
 * Category: Roofing Contractor (Trade Services)
 * Location: Fresno, CA
 * Selling Points: 24/7 Availability, Local Presence (Roosevelt borough), Expert Solutions.
 * Design Direction: Strong, trustworthy, industrial-professional with "Deep Slate" and "Safety Blue" accents.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified business data source with defensive defaults
const b = computed(() => {
  const data = live.value || {}
  return {
    title: cleanString(data.title) || 'Fresno Roofing Company LLC',
    category: cleanString(data.category) || 'Roofing Contractor',
    categories: safeArray(data.categories),
    address: cleanString(data.address),
    complete_address: data.complete_address || {},
    phone: cleanString(data.phone),
    web_site: cleanString(data.web_site),
    open_hours: data.open_hours || {},
    review_rating: safeNumber(data.review_rating) || 0,
    review_count: safeNumber(data.review_count) || 0,
    thumbnail: cleanString(data.thumbnail),
    images: safeArray(data.images),
    latitude: safeNumber(data.latitude),
    longitude: safeNumber(data.longitude || data.longtitude),
    about: safeArray(data.about),
    timezone: cleanString(data.timezone) || 'America/Los_Angeles'
  }
})

// --- SEO & Metadata ---
const businessTitle = b.value.title
const businessCity = b.value.complete_address?.city || 'Fresno'
const businessCategory = b.value.category

useSeoMeta({
  title: `${businessTitle} | Professional ${businessCategory} in ${businessCity}`,
  description: `Reliable ${businessCategory} serving ${businessCity} and surrounding areas. 24/7 emergency services, expert roof repairs, and full replacements. Contact us today.`,
  ogTitle: `${businessTitle} | ${businessCategory}`,
  ogDescription: `Top-rated roofing solutions in ${businessCity}. Available 24/7 for emergency repairs and professional installations.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory Open Graph Declarations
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.complete_address?.street,
      addressLocality: b.value.complete_address?.city,
      addressRegion: b.value.complete_address?.state,
      postalCode: b.value.complete_address?.postal_code,
      addressCountry: b.value.complete_address?.country
    },
    telephone: b.value.phone,
    geo: b.value.latitude && b.value.longitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    openingHoursSpecification: [
      { dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'], opens: '00:00', closes: '23:59' }
    ]
  })
])

// --- State Management ---
const isMenuOpen = ref(false)
const isMounted = ref(false)
const todayDay = ref('')

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

onMounted(() => {
  isMounted.value = true
  const now = new Date()
  const options: Intl.DateTimeFormatOptions = { weekday: 'long', timeZone: b.value.timezone }
  todayDay.value = new Intl.DateTimeFormat('en-US', options).format(now)
})

// --- Helpers ---
function cleanString(val: any): string {
  if (typeof val !== 'string') return ''
  const cleaned = val.trim().replace(/\s+/g, ' ')
  return (!cleaned || cleaned.toLowerCase() === 'n/a') ? '' : cleaned
}

function safeArray<T>(val: any): T[] {
  return Array.isArray(val) ? val : []
}

function safeNumber(val: any): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// --- Contact Form Logic ---
const handleFormSubmit = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Roofing Enquiry from ${form.value.name}`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  const mailtoUrl = `mailto:${b.value.phone ? 'enquiry@fresnoroofing.com' : 'contact@example.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// --- Dynamic Content ---
const services = [
  {
    id: 'repair',
    title: 'Roof Repair',
    description: 'Expert diagnostics and repairs for leaks, damaged shingles, and structural wear. We handle projects of all sizes with precision.',
    icon: 'i-lucide-wrench'
  },
  {
    id: 'replacement',
    title: 'Full Replacement',
    description: 'High-quality roofing installations using premium materials. We provide durable, aesthetic solutions tailored to Fresno\'s climate.',
    icon: 'i-lucide-house'
  },
  {
    id: 'emergency',
    title: '24/7 Emergency Service',
    description: 'Available around the clock for storm damage and critical leaks. Fast response to protect your property from further damage.',
    icon: 'i-lucide-clock'
  },
  {
    id: 'inspection',
    title: 'Professional Inspections',
    description: 'Comprehensive roof assessments for real estate transactions, insurance claims, or general maintenance planning.',
    icon: 'i-lucide-search'
  }
]

const faqs = [
  { label: 'Do you offer emergency roofing services?', content: 'Yes, we provide 24/7 emergency support for roof leaks and storm damage in the Fresno area.' },
  { label: 'What types of roofing materials do you work with?', content: 'We specialize in a variety of materials including asphalt shingles, tile roofing, and flat roof systems common in California.' },
  { label: 'Are you open on weekends?', content: 'Yes, we are open 24 hours a day, 7 days a week to serve our community.' },
  { label: 'Where is your business located?', content: `We are located at ${b.value.address || '2829 E Hamilton Ave, Fresno, CA'}.` }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-blue-100 font-sans border-t-4 border-(--brand)" 
       :style="{
         '--brand': '#2563eb',
         '--brand-dark': '#1d4ed8',
         '--brand-soft': '#eff6ff',
         '--brand-ink': '#1e40af',
         '--slate-900': '#0f172a',
         '--slate-800': '#1e293b',
         '--slate-500': '#64748b'
       }">
    
    <!-- Skip to content -->
    <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 bg-(--brand) text-white px-4 py-2 rounded-md z-50">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-slate-900 rounded-lg flex items-center justify-center text-white shrink-0">
            <UIcon name="i-lucide-shield-check" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900 leading-none">
            Fresno Roofing<br/>
            <span class="text-sm font-medium text-slate-500 uppercase tracking-widest">Company LLC</span>
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#services" class="text-sm font-semibold text-slate-600 hover:text-(--brand) transition-colors">Services</a>
          <a href="#about" class="text-sm font-semibold text-slate-600 hover:text-(--brand) transition-colors">About</a>
          <a href="#location" class="text-sm font-semibold text-slate-600 hover:text-(--brand) transition-colors">Location</a>
          <a href="#contact" class="px-5 py-2.5 bg-slate-900 text-white text-sm font-bold rounded-lg hover:bg-slate-800 transition-all shadow-sm">
            Free Estimate
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMenu"
          class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-lg outline-hidden focus-visible:ring-2 ring-(--brand)"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Nav -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl p-4 space-y-2">
          <a href="#services" @click="closeMenu" class="block px-4 py-3 text-base font-semibold text-slate-900 hover:bg-slate-50 rounded-lg">Services</a>
          <a href="#about" @click="closeMenu" class="block px-4 py-3 text-base font-semibold text-slate-900 hover:bg-slate-50 rounded-lg">About</a>
          <a href="#location" @click="closeMenu" class="block px-4 py-3 text-base font-semibold text-slate-900 hover:bg-slate-50 rounded-lg">Location</a>
          <a href="#contact" @click="closeMenu" class="block px-4 py-3 text-base font-bold text-white bg-slate-900 rounded-lg text-center">Get a Quote</a>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 md:pt-24 md:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center gap-12">
          <div class="flex-1 text-center md:text-left z-10">
            <UBadge variant="subtle" color="blue" class="mb-4 px-3 py-1 text-xs font-bold uppercase tracking-widest rounded-full">
              24/7 Professional Roofing
            </UBadge>
            <h1 class="text-4xl sm:text-5xl lg:text-7xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.1] mb-6">
              Expert Roofing Services You Can Trust in {{ businessCity }}
            </h1>
            <p class="text-lg md:text-xl text-slate-600 text-pretty mb-10 max-w-2xl leading-relaxed">
              From emergency repairs to complete roof replacements, Fresno Roofing Company LLC provides top-tier craftsmanship and 24/7 availability to protect your home and business.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center md:justify-start">
              <UButton 
                v-if="b.phone"
                :href="`tel:${b.phone}`"
                size="xl"
                icon="i-lucide-phone"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold px-8 py-4 rounded-xl shadow-lg shadow-blue-500/20"
              >
                Call (559) 532-5258
              </UButton>
              <UButton 
                href="#contact"
                size="xl"
                variant="outline"
                class="border-slate-300 text-slate-700 hover:bg-slate-50 font-bold px-8 py-4 rounded-xl"
              >
                Request a Quote
              </UButton>
            </div>
            
            <div class="mt-12 flex items-center justify-center md:justify-start gap-8 border-t border-slate-100 pt-8">
              <div class="flex flex-col">
                <span class="text-2xl font-bold text-slate-900 leading-none">24/7</span>
                <span class="text-xs font-bold text-slate-500 uppercase tracking-wider">Availability</span>
              </div>
              <div class="w-px h-10 bg-slate-200"></div>
              <div class="flex flex-col">
                <span class="text-2xl font-bold text-slate-900 leading-none">Local</span>
                <span class="text-xs font-bold text-slate-500 uppercase tracking-wider">Fresno Owned</span>
              </div>
              <div class="w-px h-10 bg-slate-200"></div>
              <div class="flex flex-col">
                <span class="text-2xl font-bold text-slate-900 leading-none">Free</span>
                <span class="text-xs font-bold text-slate-500 uppercase tracking-wider">Consultations</span>
              </div>
            </div>
          </div>

          <div class="flex-1 relative w-full aspect-4/3 md:aspect-auto">
            <div class="absolute -inset-4 bg-blue-100/50 rounded-3xl -rotate-2 -z-10"></div>
            <img 
              src="https://images.unsplash.com/photo-1635424710928-0544e8512cee?auto=format&fit=crop&q=80&w=1200" 
              alt="Professional roofing work on a modern house" 
              class="w-full h-full object-cover rounded-2xl shadow-2xl"
              width="600"
              height="800"
              fetchpriority="high"
              decoding="async"
            />
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl hidden lg:block border border-slate-100">
              <div class="flex items-center gap-4">
                <div class="size-12 bg-green-100 rounded-full flex items-center justify-center text-green-600">
                  <UIcon name="i-lucide-check-circle" class="size-7" />
                </div>
                <div>
                  <div class="text-sm font-bold text-slate-900">Licensed & Insured</div>
                  <div class="text-xs text-slate-500">Professional Contractor</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-900 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
          <div class="space-y-2">
            <div class="text-white font-bold text-lg">24/7 Availability</div>
            <div class="text-slate-400 text-sm">Always ready to help</div>
          </div>
          <div class="space-y-2">
            <div class="text-white font-bold text-lg">Emergency Repair</div>
            <div class="text-slate-400 text-sm">Rapid response teams</div>
          </div>
          <div class="space-y-2">
            <div class="text-white font-bold text-lg">Local Expertise</div>
            <div class="text-slate-400 text-sm">Based in {{ businessCity }}, CA</div>
          </div>
          <div class="space-y-2">
            <div class="text-white font-bold text-lg">Reliable Quality</div>
            <div class="text-slate-400 text-sm">Built to last</div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-5xl font-extrabold text-slate-900 mb-4 tracking-tight">Comprehensive Roofing Solutions</h2>
            <p class="text-lg text-slate-600 max-w-2xl mx-auto">We provide a full range of residential and commercial roofing services tailored to protect your property and peace of mind.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="service in services" :key="service.id" class="bg-white p-8 rounded-2xl shadow-sm hover:shadow-md transition-shadow border border-slate-100 group">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand-ink) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 text-sm leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-16 items-center">
            <div class="flex-1 order-2 lg:order-1">
              <h2 class="text-3xl md:text-4xl font-extrabold text-slate-900 mb-6 leading-tight">Serving the Fresno Community with Integrity</h2>
              <div class="space-y-6 text-slate-600 text-lg leading-relaxed">
                <p>
                  {{ businessTitle }} is a locally owned and operated roofing contractor based in the {{ b.complete_address?.borough || 'Roosevelt' }} borough of Fresno. We understand the specific challenges California weather presents to roofing systems—from the intense summer heat to seasonal storm surges.
                </p>
                <p>
                  Our mission is simple: to provide high-quality roofing services that are accessible 24/7. We pride ourselves on being a reliable partner for homeowners and businesses alike, ensuring that every project is completed with professional care and durable materials.
                </p>
              </div>
              
              <ul class="mt-8 space-y-4">
                <li v-for="item in ['Locally Owned & Operated', 'Available 24/7 For Emergencies', 'Experienced Tradespeople', 'Commitment to Safety']" :key="item" class="flex items-center gap-3 font-semibold text-slate-900">
                  <div class="size-6 bg-blue-100 rounded-full flex items-center justify-center text-blue-600 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  {{ item }}
                </li>
              </ul>
            </div>
            <div class="flex-1 order-1 lg:order-2 w-full">
              <div class="relative">
                <img 
                  v-if="b.thumbnail"
                  :src="b.thumbnail" 
                  alt="Our location in Fresno" 
                  class="w-full aspect-video lg:aspect-square object-cover rounded-2xl shadow-xl grayscale-[20%] hover:grayscale-0 transition-all"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
                <div class="absolute inset-0 ring-1 ring-inset ring-black/10 rounded-2xl"></div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA Mid -->
      <section class="py-20 bg-(--brand)">
        <div class="max-w-5xl mx-auto px-4 text-center">
          <h2 class="text-3xl md:text-5xl font-black text-white mb-8 tracking-tight">Need Urgent Roof Repair?</h2>
          <p class="text-xl text-blue-100 mb-10 text-pretty">We are on call 24 hours a day to handle your roofing emergencies. Don't wait for the damage to get worse.</p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-6">
            <UButton 
              v-if="b.phone"
              :href="`tel:${b.phone}`"
              size="xl"
              class="bg-white text-blue-700 hover:bg-blue-50 font-black px-10 py-5 rounded-2xl shadow-2xl"
              icon="i-lucide-phone-forwarded"
            >
              Call (559) 532-5258
            </UButton>
            <a href="#contact" class="text-white font-bold border-b-2 border-white/30 hover:border-white transition-all py-1">
              Or Send a Message
            </a>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12">
            <h2 class="text-3xl font-extrabold text-slate-900 mb-4">Frequently Asked Questions</h2>
            <p class="text-slate-600">Quick answers to common roofing questions.</p>
          </div>
          <UAccordion 
            :items="faqs"
            multiple
            class="space-y-4"
            :ui="{ 
              wrapper: 'flex flex-col w-full gap-4',
              container: 'bg-white rounded-xl border border-slate-200 overflow-hidden shadow-xs',
              item: { 
                padding: 'p-6 text-slate-600 leading-relaxed',
                base: 'text-left'
              },
              header: 'p-6 flex items-center justify-between font-bold text-slate-900 hover:bg-slate-50 transition-colors w-full cursor-pointer'
            }"
          />
        </div>
      </section>

      <!-- Location & Contact -->
      <section id="location" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">
            
            <!-- Contact Info & Form -->
            <div id="contact" class="scroll-mt-24">
              <h2 class="text-3xl font-extrabold text-slate-900 mb-4">Contact Us</h2>
              <p class="text-slate-600 mb-10 leading-relaxed">
                Have a question or need a quote? Fill out the form below or reach out to us directly. We are ready to help with your next roofing project.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-8 mb-12">
                <div class="space-y-1">
                  <div class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-2">Our Office</div>
                  <p class="text-slate-900 font-semibold leading-snug">
                    {{ b.address || '2829 E Hamilton Ave, Fresno, CA 93721' }}
                  </p>
                </div>
                <div class="space-y-1">
                  <div class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-2">Call Anytime</div>
                  <p v-if="b.phone" class="text-(--brand-ink) font-bold text-lg">
                    {{ b.phone }}
                  </p>
                  <p class="text-xs text-slate-500 font-medium">Available 24/7</p>
                </div>
              </div>

              <!-- Contact Form -->
              <form @submit.prevent="handleFormSubmit" class="bg-slate-50 p-6 md:p-8 rounded-2xl border border-slate-200 space-y-5">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off">
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Name *</label>
                    <input 
                      id="name"
                      v-model="form.name"
                      type="text" 
                      required
                      maxlength="100"
                      class="w-full px-4 py-3 bg-white border border-slate-200 rounded-lg focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all text-slate-900"
                      placeholder="Your name"
                    >
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input 
                      id="email"
                      v-model="form.email"
                      type="email" 
                      required
                      maxlength="254"
                      class="w-full px-4 py-3 bg-white border border-slate-200 rounded-lg focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all text-slate-900"
                      placeholder="email@example.com"
                    >
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number</label>
                  <input 
                    id="phone"
                    v-model="form.phone"
                    type="tel" 
                    maxlength="30"
                    class="w-full px-4 py-3 bg-white border border-slate-200 rounded-lg focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all text-slate-900"
                    placeholder="(555) 000-0000"
                  >
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">How can we help? *</label>
                  <textarea 
                    id="message"
                    v-model="form.message"
                    required
                    rows="4"
                    maxlength="2000"
                    class="w-full px-4 py-3 bg-white border border-slate-200 rounded-lg focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all text-slate-900"
                    placeholder="Describe your roofing needs..."
                  ></textarea>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full py-4 bg-slate-900 text-white font-bold rounded-xl hover:bg-slate-800 disabled:bg-slate-400 transition-all shadow-lg flex items-center justify-center gap-2"
                  >
                    <span v-if="formStatus === 'sending'">Opening Mail Client...</span>
                    <span v-else>Send Enquiry</span>
                    <UIcon v-if="formStatus !== 'sending'" name="i-lucide-arrow-right" class="size-5" />
                  </button>
                  <p class="mt-4 text-[11px] text-slate-500 text-center uppercase tracking-widest font-bold">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formStatus === 'success'" class="p-4 bg-green-50 border border-green-200 rounded-lg text-green-700 text-sm font-medium" aria-live="polite">
                  Thank you! Your email application should have opened. If it didn't, please email us directly at <strong>{{ b.phone ? 'enquiry@fresnoroofing.com' : 'contact@example.com' }}</strong>.
                </div>
                <div v-if="formStatus === 'error'" class="p-4 bg-red-50 border border-red-200 rounded-lg text-red-700 text-sm font-medium" aria-live="polite">
                  Please fill in all required fields marked with an asterisk (*).
                </div>
              </form>
            </div>

            <!-- Map Column -->
            <div class="space-y-8">
              <div class="relative w-full aspect-square md:aspect-auto md:h-full min-h-[400px] bg-slate-100 rounded-2xl overflow-hidden border border-slate-200 shadow-sm group">
                <!-- Fallback Map Link if no iframe used -->
                <iframe 
                  v-if="b.address"
                  width="100%" 
                  height="100%" 
                  style="border:0" 
                  loading="lazy" 
                  allowfullscreen 
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(b.address)}&center=${b.latitude},${b.longitude}&zoom=14`"
                  class="grayscale group-hover:grayscale-0 transition-all duration-500"
                ></iframe>
                
                <div class="absolute bottom-6 right-6 flex flex-col gap-2">
                  <a 
                    :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address || '')}`" 
                    target="_blank" 
                    rel="noopener noreferrer"
                    class="bg-white px-5 py-3 rounded-xl shadow-lg text-slate-900 font-bold flex items-center gap-2 hover:bg-slate-50 transition-colors"
                  >
                    <UIcon name="i-lucide-map-pin" class="size-5 text-blue-600" />
                    Get Directions
                  </a>
                </div>
              </div>

              <!-- Opening Hours -->
              <div class="bg-white p-8 rounded-2xl border border-slate-100 shadow-sm">
                <div class="flex items-center gap-2 mb-6">
                  <UIcon name="i-lucide-clock" class="size-5 text-blue-600" />
                  <h3 class="text-xl font-extrabold text-slate-900">Operating Hours</h3>
                </div>
                <div class="space-y-3">
                  <div v-for="(hours, day) in b.open_hours" :key="day" 
                       class="flex justify-between items-center py-2 border-b border-slate-50 last:border-0"
                       :class="{ 'bg-blue-50/50 -mx-4 px-4 rounded-lg': isMounted && day === todayDay }">
                    <span class="font-bold text-slate-700" :class="{ 'text-(--brand-ink)': isMounted && day === todayDay }">{{ day }}</span>
                    <div class="flex flex-col items-end">
                      <span v-for="h in hours" :key="h" class="text-sm font-medium text-slate-600">
                        {{ h }}
                      </span>
                    </div>
                  </div>
                </div>
                <div class="mt-6 p-4 bg-slate-900 rounded-xl text-center">
                  <span class="text-white text-sm font-bold uppercase tracking-widest">Always Open &bull; 24/7 Support</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-100 py-16 md:py-24">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12">
          <div class="col-span-1 md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-slate-900 rounded-lg flex items-center justify-center text-white shrink-0">
                <UIcon name="i-lucide-shield-check" class="size-5" />
              </div>
              <span class="text-xl font-bold tracking-tight text-slate-900">Fresno Roofing</span>
            </div>
            <p class="text-slate-500 max-w-sm leading-relaxed mb-8">
              Providing professional roofing services across Fresno, CA. From minor leaks to full installations, we are committed to excellence and 24/7 availability.
            </p>
            <div class="flex gap-4">
              <a v-if="b.link" :href="b.link" target="_blank" rel="noopener" class="size-10 rounded-full bg-slate-50 flex items-center justify-center text-slate-400 hover:text-(--brand) hover:bg-white border border-transparent hover:border-slate-200 transition-all">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </a>
            </div>
          </div>
          
          <div>
            <h4 class="text-slate-900 font-bold mb-6">Navigation</h4>
            <ul class="space-y-4">
              <li><a href="#services" class="text-slate-500 hover:text-(--brand) transition-colors text-sm font-medium">Services</a></li>
              <li><a href="#about" class="text-slate-500 hover:text-(--brand) transition-colors text-sm font-medium">Our Story</a></li>
              <li><a href="#location" class="text-slate-500 hover:text-(--brand) transition-colors text-sm font-medium">Location</a></li>
              <li><a href="#contact" class="text-slate-500 hover:text-(--brand) transition-colors text-sm font-medium">Free Quote</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-slate-900 font-bold mb-6">Contact</h4>
            <ul class="space-y-4">
              <li v-if="b.phone" class="text-slate-500 text-sm font-medium">{{ b.phone }}</li>
              <li class="text-slate-500 text-sm font-medium">2829 E Hamilton Ave<br/>Fresno, CA 93721</li>
              <li class="text-slate-900 text-sm font-bold mt-2">Available 24/7</li>
            </ul>
          </div>
        </div>

        <div class="mt-16 pt-8 border-t border-slate-50 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-slate-400 text-sm">
            &copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.
          </p>
          <div class="flex gap-8 text-xs font-bold text-slate-400 uppercase tracking-widest">
            <span>Roosevelt Borough</span>
            <span>Fresno, California</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white/95 backdrop-blur-md border-t border-slate-200 p-4 z-50 shadow-[0_-8px_30px_rgb(0,0,0,0.08)] pb-[env(safe-area-inset-bottom,16px)]">
      <div class="flex gap-3 max-w-lg mx-auto">
        <UButton 
          v-if="b.phone"
          :href="`tel:${b.phone}`"
          size="xl"
          block
          icon="i-lucide-phone"
          class="bg-slate-900 hover:bg-slate-800 text-white font-bold rounded-xl flex-1 py-4"
        >
          Call
        </UButton>
        <UButton 
          :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address || '')}`"
          target="_blank"
          size="xl"
          block
          icon="i-lucide-map"
          variant="outline"
          class="border-slate-200 text-slate-900 font-bold rounded-xl flex-1 py-4"
        >
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom variable usage for Tailwind v4 */
:root {
  --brand: #2563eb;
  --brand-dark: #1d4ed8;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.text-balance {
  text-wrap: balance;
}

.text-pretty {
  text-wrap: pretty;
}
</style>
</template>
