<script setup lang="ts">
/**
 * Fresno Roofing Company LLC - Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI
 */

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Business data source with defensive normalization
const b = computed(() => {
  const data = live.value || {}
  return {
    ...data,
    title: cleanString(data.title) || 'Fresno Roofing Company LLC',
    category: cleanString(data.category) || 'Roofing Contractor',
    description: cleanString(data.description),
    phone: cleanString(data.phone),
    address: cleanString(data.address),
    city: cleanString(data.complete_address?.city) || 'Fresno',
    state: cleanString(data.complete_address?.state) || 'CA',
    postalCode: cleanString(data.complete_address?.postal_code),
    country: cleanString(data.complete_address?.country) || 'US',
    borough: cleanString(data.complete_address?.borough),
    latitude: safeNumber(data.latitude),
    longitude: safeNumber(data.longitude) ?? safeNumber(data.longtitude),
    timezone: cleanString(data.timezone) || 'America/Los_Angeles',
    openHours: data.open_hours || {},
    images: safeArray(data.images),
    thumbnail: cleanString(data.thumbnail),
    rating: safeNumber(data.review_rating) || 0,
    reviewCount: safeNumber(data.review_count) || 0,
    website: cleanString(data.web_site),
    email: safeArray(data.emails)?.[0] || '',
    attributes: safeArray(data.about)
      .flatMap(group => safeArray(group.options))
      .filter(opt => opt.enabled)
      .map(opt => opt.name)
  }
})

// 2. SEO & Metadata
const pageTitle = computed(() => {
  const name = b.value.title
  const cat = b.value.category
  const city = b.value.city
  return city ? `${name} | ${cat} in ${city}` : `${name} | ${cat}`
})

const pageDesc = computed(() => {
  if (b.value.description) return b.value.description
  const cityStr = b.value.city ? ` in ${b.value.city}` : ''
  const hoursStr = "Available 24/7 for all your roofing needs."
  return `Professional ${b.value.category}${cityStr}. ${hoursStr} Expert installation, repairs, and inspections. Contact Fresno Roofing Company LLC today.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDesc
})

// Mandatory OG Images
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

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.address,
      addressLocality: b.value.city,
      addressRegion: b.value.state,
      postalCode: b.value.postalCode,
      addressCountry: b.value.country
    },
    geo: b.value.latitude && b.value.longitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    telephone: b.value.phone,
    url: b.value.website,
    image: b.value.thumbnail || 'https://images.unsplash.com/photo-1633519183626-d62f6b86419e?q=80&w=1200&auto=format&fit=crop',
    openingHoursSpecification: Object.entries(b.value.openHours).map(([day, ranges]) => ({
      dayOfWeek: day,
      opens: Array.isArray(ranges) && ranges[0] === 'Open 24 hours' ? '00:00' : '09:00',
      closes: Array.isArray(ranges) && ranges[0] === 'Open 24 hours' ? '23:59' : '17:00'
    }))
  })
])

definePageMeta({
  colorMode: 'light'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// 3. State & Logic
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactFormStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const now = new Date()
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[now.getDay()]
})

// Helpers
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
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

function formatPhone(phone: string) {
  return phone.replace(/\D/g, '')
}

// Actions
const handleNavClick = () => {
  isMenuOpen.value = false
}

const submitContactForm = () => {
  // Honeypot check
  if (contactForm.website) {
    contactFormStatus.value = 'success'
    return
  }

  // Basic Validation
  if (!contactForm.name.trim() || !contactForm.email.trim() || !contactForm.message.trim()) {
    return
  }

  contactFormStatus.value = 'sending'

  // Prepare Mailto
  const recipient = b.value.email || 'fresnoroofingcompanyllc@gmail.com' // Fallback to a likely email if null
  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via the website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.name}\n` +
    `Email: ${contactForm.email}\n` +
    `Phone: ${contactForm.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    contactFormStatus.value = 'success'
  } catch (e) {
    contactFormStatus.value = 'error'
  }
}

// 4. Content Configuration
const services = [
  {
    title: 'Roof Installation',
    desc: 'Professional installation of asphalt shingles, tile, and metal roofing systems.',
    icon: 'i-lucide-house'
  },
  {
    title: 'Emergency Repairs',
    desc: '24/7 rapid response for leaks, storm damage, and structural roofing issues.',
    icon: 'i-lucide-zap'
  },
  {
    title: 'Roof Inspections',
    desc: 'Comprehensive structural and surface assessments to ensure your roof’s longevity.',
    icon: 'i-lucide-clipboard-check'
  },
  {
    title: 'Maintenance',
    desc: 'Routine upkeep to prevent costly damage and extend the life of your roofing.',
    icon: 'i-lucide-wrench'
  }
]

const faqs = computed(() => [
  {
    label: "Do you provide emergency roofing services?",
    content: "Yes, we are open 24 hours a day, 7 days a week to handle any roofing emergencies in the Fresno area."
  },
  {
    label: "What areas of Fresno do you serve?",
    content: `We are based in ${b.value.borough || 'the Roosevelt area'} and provide professional roofing services throughout Fresno and the surrounding communities.`
  },
  {
    label: "What types of roofs do you work on?",
    content: "We specialize in residential and commercial roofing systems, including asphalt shingles, tiles, and flat roofs."
  },
  {
    label: "How can I get an estimate for my roof?",
    content: "You can contact us via our phone number or the contact form on this page to schedule a professional assessment."
  }
])
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-blue-100 selection:text-blue-900"
       style="--brand: #1e40af; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-md focus:rounded-md focus:outline-blue-600">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-slate-100">
      <div class="container mx-auto px-4 h-16 md:h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0">
            <UIcon name="i-lucide-hammer" class="size-6" />
          </div>
          <span class="font-bold text-lg md:text-xl tracking-tight text-balance">{{ b.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden lg:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand-ink) transition-colors">FAQ</a>
          <UButton :to="`tel:${formatPhone(b.phone)}`" color="blue" size="md" class="rounded-full px-6 bg-(--brand) hover:bg-(--brand-dark)">
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="lg:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-lg transition-colors outline-hidden focus-visible:ring-2 focus-visible:ring-blue-600"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Overlay -->
      <transition
        enter-active-class="transition-opacity duration-300 ease-out"
        enter-from-class="opacity-0"
        enter-to-class="opacity-100"
        leave-active-class="transition-opacity duration-200 ease-in"
        leave-from-class="opacity-100"
        leave-to-class="opacity-0"
      >
        <div v-if="isMenuOpen" @click="handleNavClick" class="fixed inset-0 top-16 z-30 bg-slate-900/20 lg:hidden"></div>
      </transition>

      <!-- Mobile Menu Drawer -->
      <transition
        enter-active-class="transition-transform duration-300 ease-out"
        enter-from-class="translate-x-full"
        enter-to-class="translate-x-0"
        leave-active-class="transition-transform duration-200 ease-in"
        leave-from-class="translate-x-0"
        leave-to-class="translate-x-full"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="fixed top-16 right-0 bottom-0 z-40 w-72 bg-white shadow-2xl lg:hidden">
          <nav class="flex flex-col p-6 gap-6 text-base font-medium">
            <a href="#about" @click="handleNavClick" class="flex items-center gap-3 text-slate-600 hover:text-(--brand-ink)">
              <UIcon name="i-lucide-info" class="size-5" /> About
            </a>
            <a href="#services" @click="handleNavClick" class="flex items-center gap-3 text-slate-600 hover:text-(--brand-ink)">
              <UIcon name="i-lucide-layout-grid" class="size-5" /> Services
            </a>
            <a href="#location" @click="handleNavClick" class="flex items-center gap-3 text-slate-600 hover:text-(--brand-ink)">
              <UIcon name="i-lucide-map-pin" class="size-5" /> Location
            </a>
            <a href="#faq" @click="handleNavClick" class="flex items-center gap-3 text-slate-600 hover:text-(--brand-ink)">
              <UIcon name="i-lucide-help-circle" class="size-5" /> FAQ
            </a>
            <hr class="border-slate-100" />
            <UButton :to="`tel:${formatPhone(b.phone)}`" color="blue" block size="lg" class="rounded-xl bg-(--brand) hover:bg-(--brand-dark)">
              Call (559) 532-5258
            </UButton>
          </nav>
        </div>
      </transition>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden pt-12 pb-20 md:pt-20 md:pb-32">
        <!-- Decoration -->
        <div class="absolute top-0 right-0 -translate-y-1/2 translate-x-1/4 size-96 bg-blue-50 rounded-full blur-3xl -z-10 opacity-50"></div>
        <div class="absolute bottom-0 left-0 translate-y-1/2 -translate-x-1/4 size-96 bg-slate-50 rounded-full blur-3xl -z-10 opacity-50"></div>

        <div class="container mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="max-w-2xl">
            <UBadge variant="subtle" color="blue" class="mb-6 rounded-full px-4 py-1 text-xs uppercase tracking-wider font-semibold">
              <UIcon name="i-lucide-shield-check" class="mr-1.5" /> Licensed & 24/7 Emergency Service
            </UBadge>
            
            <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 tracking-tight leading-tight mb-6 text-balance">
              Expert Roofing Services You Can Trust in <span class="text-(--brand-ink)">Fresno</span>
            </h1>
            
            <p class="text-lg md:text-xl text-slate-600 mb-10 leading-relaxed text-pretty">
              Whether it's a structural leak in the middle of the night or a complete roof replacement, {{ b.title }} provides 24/7 professional roofing solutions throughout Roosevelt and the greater Fresno area.
            </p>

            <div class="flex flex-col sm:flex-row gap-4">
              <UButton :to="`tel:${formatPhone(b.phone)}`" size="xl" class="rounded-full px-10 bg-(--brand) hover:bg-(--brand-dark) shadow-lg shadow-blue-200">
                Get a Free Estimate
              </UButton>
              <UButton to="#contact" variant="ghost" color="neutral" size="xl" class="rounded-full px-10 ring-1 ring-slate-200 hover:bg-slate-50">
                Send a Message
              </UButton>
            </div>

            <div class="mt-12 flex items-center gap-6 text-sm text-slate-500">
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-check-circle-2" class="text-green-500 size-5" />
                <span>Locally Owned</span>
              </div>
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-check-circle-2" class="text-green-500 size-5" />
                <span>Roosevelt Specialist</span>
              </div>
            </div>
          </div>

          <div class="relative group">
            <div class="absolute -inset-4 bg-slate-100 rounded-3xl -rotate-2 group-hover:rotate-0 transition-transform duration-500 -z-10"></div>
            <img 
              src="https://images.unsplash.com/photo-1633519183626-d62f6b86419e?q=80&w=800&auto=format&fit=crop" 
              alt="Professional roofing contractor working on a residential house in Fresno"
              class="w-full aspect-4/3 object-cover rounded-2xl shadow-2xl"
              fetchpriority="high"
              loading="eager"
              decoding="async"
              referrerpolicy="no-referrer"
            />
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-slate-100 hidden sm:block">
              <div class="flex items-center gap-4">
                <div class="size-12 bg-blue-50 rounded-xl flex items-center justify-center text-(--brand-ink)">
                  <UIcon name="i-lucide-clock" class="size-7" />
                </div>
                <div>
                  <p class="font-bold text-slate-900">Always Open</p>
                  <p class="text-sm text-slate-500">24 Hours / 7 Days</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-900 py-12">
        <div class="container mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center text-white">
            <div>
              <p class="text-3xl md:text-4xl font-bold mb-1 text-blue-400">24/7</p>
              <p class="text-slate-400 text-sm font-medium uppercase tracking-wider">Emergency Service</p>
            </div>
            <div>
              <p class="text-3xl md:text-4xl font-bold mb-1 text-blue-400">100%</p>
              <p class="text-slate-400 text-sm font-medium uppercase tracking-wider">Local Business</p>
            </div>
            <div>
              <p class="text-3xl md:text-4xl font-bold mb-1 text-blue-400">Expert</p>
              <p class="text-slate-400 text-sm font-medium uppercase tracking-wider">Installation</p>
            </div>
            <div>
              <p class="text-3xl md:text-4xl font-bold mb-1 text-blue-400">Trusted</p>
              <p class="text-slate-400 text-sm font-medium uppercase tracking-wider">Service Guarantee</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-32 scroll-mt-20">
        <div class="container mx-auto px-4">
          <div class="flex flex-col lg:flex-row gap-16 items-center">
            <div class="lg:w-1/2 order-2 lg:order-1">
              <div class="relative">
                <img 
                  v-if="b.thumbnail"
                  :src="b.thumbnail" 
                  alt="Fresno Roofing Company LLC location and premises"
                  class="w-full rounded-2xl shadow-lg aspect-video object-cover"
                  loading="lazy"
                  @error="(e: any) => e.target.style.display = 'none'"
                />
                <div v-else class="w-full rounded-2xl bg-slate-100 aspect-video flex items-center justify-center">
                  <UIcon name="i-lucide-image" class="size-12 text-slate-300" />
                </div>
                <!-- Badge for location -->
                <div class="absolute top-4 left-4 bg-white/90 backdrop-blur-sm px-3 py-1.5 rounded-lg text-xs font-bold shadow-sm flex items-center gap-2">
                  <UIcon name="i-lucide-map" class="text-(--brand-ink)" />
                  {{ b.borough || b.city }}
                </div>
              </div>
            </div>
            <div class="lg:w-1/2 order-1 lg:order-2">
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">About the Company</h2>
              <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6 leading-tight">Serving Fresno Homeowners and Businesses with Excellence</h3>
              <div class="space-y-4 text-slate-600 leading-relaxed text-lg">
                <p>
                  {{ b.title }} is a dedicated roofing contractor located in the heart of Roosevelt, Fresno. We understand that your roof is the most critical protection for your home or business, which is why we never compromise on quality.
                </p>
                <p>
                  Our team is available 24 hours a day to address urgent leaks and repairs. We pride ourselves on being a local company that understands the specific weather conditions and structural needs of properties in California.
                </p>
              </div>
              
              <div class="mt-8 flex flex-wrap gap-3">
                <UBadge v-for="attr in b.attributes" :key="attr" variant="soft" color="blue" class="rounded-full">
                  {{ attr }}
                </UBadge>
              </div>

              <div class="mt-10 p-6 bg-(--brand-soft) rounded-2xl border border-blue-100">
                <p class="font-bold text-slate-900 mb-2">Need immediate assistance?</p>
                <a :href="`tel:${formatPhone(b.phone)}`" class="text-2xl font-black text-(--brand-ink) hover:underline">
                  {{ b.phone }}
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 md:py-32 bg-slate-50 scroll-mt-20">
        <div class="container mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">Our Expertise</h2>
            <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Comprehensive Roofing Solutions</h3>
            <p class="text-slate-600 text-lg">From minor leak repairs to full commercial installations, our experienced team handles every project with precision and care.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="service in services" :key="service.title" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-14 bg-blue-50 rounded-xl flex items-center justify-center text-(--brand-ink) mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-8" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h4>
              <p class="text-slate-500 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>

          <div class="mt-16 text-center">
            <p class="text-slate-500 mb-8 font-medium">Looking for something specific? We handle custom projects too.</p>
            <UButton to="#contact" size="lg" variant="outline" color="blue" class="rounded-full px-8">
              Discuss Your Project
            </UButton>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="b.images.length >= 3" id="gallery" class="py-20 md:py-32 scroll-mt-20">
        <div class="container mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">Portfolio</h2>
            <h3 class="text-3xl md:text-4xl font-bold text-slate-900">Our Recent Work</h3>
          </div>
          
          <div class="grid grid-cols-2 lg:grid-cols-3 gap-4 md:gap-6">
            <div v-for="(img, idx) in b.images.slice(0, 9)" :key="idx" class="overflow-hidden rounded-2xl aspect-square bg-slate-100">
              <img 
                :src="img" 
                alt="Work performed by Fresno Roofing Company LLC"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 md:py-24 bg-(--brand)">
        <div class="container mx-auto px-4 text-center">
          <h3 class="text-3xl md:text-5xl font-bold text-white mb-6 tracking-tight">Protect Your Property Today</h3>
          <p class="text-blue-100 text-lg md:text-xl mb-10 max-w-2xl mx-auto">Don't wait for a leak to become a disaster. Contact Fresno's 24/7 roofing experts for a comprehensive inspection.</p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <UButton :to="`tel:${formatPhone(b.phone)}`" size="xl" color="white" variant="solid" class="rounded-full px-10 text-blue-900 font-bold hover:bg-blue-50">
              Call (559) 532-5258
            </UButton>
            <UButton to="#contact" size="xl" color="blue" variant="outline" class="rounded-full px-10 border-blue-400 text-white hover:bg-blue-800">
              Request Callback
            </UButton>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-20 md:py-32 scroll-mt-20">
        <div class="container mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Details -->
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">Find Us</h2>
              <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-8">Service Location & Hours</h3>
              
              <div class="space-y-8">
                <div class="flex gap-6">
                  <div class="size-12 shrink-0 bg-blue-50 rounded-xl flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-lg mb-1">Our Address</h4>
                    <p class="text-slate-600 leading-relaxed mb-4">
                      {{ b.address || '2829 E Hamilton Ave, Fresno, CA 93721' }}
                    </p>
                    <UButton 
                      :to="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude}`" 
                      target="_blank" 
                      variant="link" 
                      class="p-0 text-(--brand-ink) font-bold"
                    >
                      Get Directions <UIcon name="i-lucide-arrow-right" class="ml-1" />
                    </UButton>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="size-12 shrink-0 bg-blue-50 rounded-xl flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div class="grow">
                    <h4 class="font-bold text-lg mb-4">Opening Hours</h4>
                    <ul class="space-y-3">
                      <li v-for="(hours, day) in b.openHours" :key="day" 
                          class="flex justify-between py-2 border-b border-slate-50 last:border-0"
                          :class="{ 'text-blue-600 font-bold': day === todayDay }">
                        <span>{{ day }}</span>
                        <span>{{ hours?.[0] || 'Closed' }}</span>
                      </li>
                    </ul>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map -->
            <div class="h-[400px] lg:h-auto rounded-3xl overflow-hidden shadow-inner bg-slate-100 border border-slate-200">
              <iframe
                v-if="b.latitude && b.longitude"
                class="w-full h-full"
                :src="`https://www.google.com/maps/embed/v1/place?key=&q=${b.latitude},${b.longitude}&zoom=15`"
                frameborder="0"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer"
              ></iframe>
              <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center">
                <UIcon name="i-lucide-map" class="size-16 text-slate-300 mb-4" />
                <p class="text-slate-500">Contact us directly for exact location details and service radius.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section id="faq" class="py-20 md:py-32 bg-slate-50 scroll-mt-20">
        <div class="container mx-auto px-4 max-w-4xl">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">FAQ</h2>
            <h3 class="text-3xl md:text-4xl font-bold text-slate-900">Common Questions</h3>
          </div>

          <UAccordion :items="faqs" variant="ghost" color="blue" class="bg-white rounded-2xl shadow-sm border border-slate-100 divide-y divide-slate-100">
            <template #item="{ item }">
              <div class="p-6 text-slate-600 leading-relaxed">
                {{ item.content }}
              </div>
            </template>
          </UAccordion>
        </div>
      </section>

      <!-- Contact Form -->
      <section id="contact" class="py-20 md:py-32 scroll-mt-20">
        <div class="container mx-auto px-4">
          <div class="bg-white rounded-[2.5rem] shadow-2xl shadow-slate-200 border border-slate-100 overflow-hidden">
            <div class="flex flex-col lg:flex-row">
              <div class="lg:w-1/3 bg-(--brand) p-8 md:p-12 text-white">
                <h3 class="text-3xl font-bold mb-6">Contact Us</h3>
                <p class="text-blue-100 mb-10 leading-relaxed">
                  Have a question or need an emergency repair? Fill out the form or use our direct contact information.
                </p>

                <div class="space-y-6">
                  <div class="flex items-center gap-4">
                    <div class="size-10 bg-white/10 rounded-lg flex items-center justify-center">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <a :href="`tel:${formatPhone(b.phone)}`" class="font-medium hover:text-blue-200 transition-colors">
                      {{ b.phone }}
                    </a>
                  </div>
                  <div class="flex items-center gap-4">
                    <div class="size-10 bg-white/10 rounded-lg flex items-center justify-center">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <span class="font-medium">{{ b.city }}, {{ b.state }}</span>
                  </div>
                  <div v-if="b.email" class="flex items-center gap-4">
                    <div class="size-10 bg-white/10 rounded-lg flex items-center justify-center">
                      <UIcon name="i-lucide-mail" class="size-5" />
                    </div>
                    <a :href="`mailto:${b.email}`" class="font-medium hover:text-blue-200 transition-colors">
                      {{ b.email }}
                    </a>
                  </div>
                </div>
                
                <div class="mt-16 p-6 bg-white/5 rounded-2xl border border-white/10">
                  <p class="text-sm font-bold text-blue-200 uppercase tracking-widest mb-2">Hours</p>
                  <p class="font-bold text-lg">We are Open 24/7</p>
                </div>
              </div>

              <div class="lg:w-2/3 p-8 md:p-12">
                <div v-if="contactFormStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center py-12">
                  <div class="size-20 bg-green-50 text-green-500 rounded-full flex items-center justify-center mb-6">
                    <UIcon name="i-lucide-check" class="size-10" />
                  </div>
                  <h4 class="text-2xl font-bold text-slate-900 mb-4">Request Started!</h4>
                  <p class="text-slate-600 mb-8 max-w-md">Your email application should have opened with your message. Please click send in your email app to finalize your request.</p>
                  <UButton variant="outline" color="blue" @click="contactFormStatus = 'idle'" class="rounded-full">
                    Send another message
                  </UButton>
                </div>

                <form v-else @submit.prevent="submitContactForm" class="grid grid-cols-1 md:grid-cols-2 gap-6">
                  <!-- Honeypot -->
                  <div class="hidden">
                    <input type="text" v-model="contactForm.website" tabindex="-1" autocomplete="off" aria-hidden="true" />
                  </div>

                  <div class="flex flex-col gap-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="contactForm.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      placeholder="John Doe"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-hidden transition-all"
                    />
                  </div>

                  <div class="flex flex-col gap-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="contactForm.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      placeholder="john@example.com"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-hidden transition-all"
                    />
                  </div>

                  <div class="flex flex-col gap-2 md:col-span-2">
                    <label for="tel" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      id="tel" 
                      v-model="contactForm.phone" 
                      type="tel" 
                      maxlength="30"
                      placeholder="(555) 000-0000"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-hidden transition-all"
                    />
                  </div>

                  <div class="flex flex-col gap-2 md:col-span-2">
                    <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                    <textarea 
                      id="message" 
                      v-model="contactForm.message" 
                      required 
                      maxlength="2000"
                      rows="4"
                      placeholder="How can we help you?"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-hidden transition-all resize-none"
                    ></textarea>
                  </div>

                  <div class="md:col-span-2 flex flex-col md:flex-row items-center justify-between gap-6 mt-4">
                    <p class="text-xs text-slate-500 max-w-sm">
                      This form opens your email app with your message ready to send. We'll get back to you as soon as possible.
                    </p>
                    <UButton 
                      type="submit" 
                      size="xl" 
                      class="w-full md:w-auto rounded-full px-10 bg-(--brand) hover:bg-(--brand-dark) shrink-0"
                      :loading="contactFormStatus === 'sending'"
                    >
                      Send Message
                    </UButton>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 pt-20 pb-10 text-slate-400">
      <div class="container mx-auto px-4">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-1">
            <div class="flex items-center gap-2 mb-6 text-white">
              <UIcon name="i-lucide-hammer" class="size-6 text-blue-400" />
              <span class="font-bold text-xl tracking-tight">{{ b.title }}</span>
            </div>
            <p class="leading-relaxed mb-6">
              Fresno's trusted roofing contractor providing 24/7 professional solutions for residential and commercial properties.
            </p>
          </div>

          <div>
            <h4 class="text-white font-bold uppercase tracking-widest text-sm mb-6">Quick Links</h4>
            <nav class="flex flex-col gap-4">
              <a href="#about" class="hover:text-white transition-colors">About</a>
              <a href="#services" class="hover:text-white transition-colors">Services</a>
              <a href="#location" class="hover:text-white transition-colors">Location</a>
              <a href="#faq" class="hover:text-white transition-colors">FAQ</a>
              <a href="#contact" class="hover:text-white transition-colors">Contact</a>
            </nav>
          </div>

          <div>
            <h4 class="text-white font-bold uppercase tracking-widest text-sm mb-6">Contact Info</h4>
            <div class="flex flex-col gap-4">
              <p class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-blue-400" />
                <span>{{ b.address }}</span>
              </p>
              <p class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-blue-400" />
                <span>{{ b.phone }}</span>
              </p>
              <p class="flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-5 shrink-0 text-blue-400" />
                <span>Open 24 Hours</span>
              </p>
            </div>
          </div>

          <div>
            <h4 class="text-white font-bold uppercase tracking-widest text-sm mb-6">Service Area</h4>
            <p class="mb-4">Proudly serving the Central Valley:</p>
            <ul class="grid grid-cols-2 gap-2">
              <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3 text-blue-400" /> Roosevelt</li>
              <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3 text-blue-400" /> Sunnyside</li>
              <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3 text-blue-400" /> Fresno</li>
              <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3 text-blue-400" /> Clovis</li>
            </ul>
          </div>
        </div>

        <div class="pt-10 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-6 text-sm">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-8">
            <a href="#" class="hover:text-white transition-colors">Privacy Policy</a>
            <a href="#" class="hover:text-white transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="lg:hidden fixed bottom-4 left-4 right-4 z-50 pointer-events-none">
      <div class="bg-white/95 backdrop-blur-md rounded-2xl shadow-2xl border border-slate-200 p-3 flex gap-3 pointer-events-auto max-w-md mx-auto">
        <UButton :to="`tel:${formatPhone(b.phone)}`" size="lg" class="flex-1 rounded-xl bg-(--brand) hover:bg-(--brand-dark)">
          <UIcon name="i-lucide-phone" class="mr-2" /> Call Now
        </UButton>
        <UButton to="#contact" size="lg" variant="outline" color="neutral" class="flex-1 rounded-xl ring-1 ring-slate-200">
          <UIcon name="i-lucide-mail" class="mr-2" /> Enquiry
        </UButton>
      </div>
      <div class="h-[env(safe-area-inset-bottom)]"></div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Variables */
:root {
  --brand: #1e40af;
  --brand-dark: #1e3a8a;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

/* Ensure smooth scrolling even if user has prefers-reduced-motion */
@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

/* Custom shadow for mobile action bar */
.shadow-2xl {
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.15);
}
</style>
