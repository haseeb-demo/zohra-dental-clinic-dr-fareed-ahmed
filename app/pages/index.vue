<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawInfo } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawInfo.value || {})

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') {
    return ''
  }
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') {
    return null
  }
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

const title = computed(() => cleanString(b.value?.title) || 'Zohra Dental Clinic')
const category = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const phone = computed(() => cleanString(b.value?.phone))
const thumbnail = computed(() => cleanString(b.value?.thumbnail))
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 0)
const reviewRating = computed(() => safeNumber(b.value?.review_rating) || 5.0)

const addressObj = computed(() => b.value?.complete_address || {})
const fullAddressStr = computed(() => {
  const addr = addressObj.value
  const parts = [
    cleanString(addr?.street),
    cleanString(addr?.borough),
    cleanString(addr?.city),
    cleanString(addr?.postal_code),
    cleanString(addr?.country)
  ].filter(Boolean)
  if (parts.length > 0) return parts.join(', ')
  return cleanString(b.value?.address) || 'Karachi, Pakistan'
})

const city = computed(() => cleanString(addressObj.value?.city) || 'Karachi')
const borough = computed(() => cleanString(addressObj.value?.borough) || cleanString(addressObj.value?.street) || 'PECHS')

const latitude = computed(() => safeNumber(b.value?.latitude) || 24.8739752)
const longitude = computed(() => safeNumber(b.value?.longitude) || safeNumber(b.value?.longtitude) || 67.0615562)

const mapsEmbedUrl = computed(() => {
  const lat = latitude.value
  const lng = longitude.value
  if (lat && lng) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  const query = encodeURIComponent(fullAddressStr.value)
  return `https://maps.google.com/maps?q=${query}&z=15&output=embed`
})

const directionsUrl = computed(() => {
  const lat = latitude.value
  const lng = longitude.value
  if (lat && lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddressStr.value)}`
})

const openHours = computed(() => {
  const oh = b.value?.open_hours
  if (oh && typeof oh === 'object') {
    return oh as Record<string, string[]>
  }
  return {}
})

const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const currentDayName = ref('')
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    currentDayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = days[new Date().getDay()] || ''
  }
})

const reviewsList = computed(() => {
  const reviews = safeArray(b.value?.user_reviews)
  const extended = safeArray(b.value?.user_reviews_extended)
  const combined = [...reviews, ...extended]
  
  const map = new Map()
  for (const rev of combined) {
    if (rev && typeof rev === 'object') {
      const id = (rev as any).review_id || (rev as any).Name + (rev as any).published_at
      if (!map.has(id)) {
        const text = cleanString((rev as any).text_original) || cleanString((rev as any).text_translated) || cleanString((rev as any).Description)
        if (text) {
          map.set(id, {
            id,
            name: cleanString((rev as any).Name) || 'Patient',
            picture: cleanString((rev as any).ProfilePicture),
            rating: safeNumber((rev as any).Rating) || 5,
            text,
            date: cleanString((rev as any).published_at)?.split('T')[0] || cleanString((rev as any).When) || 'Recent'
          })
        }
      }
    }
  }
  return Array.from(map.values()).slice(0, 6)
})

const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    return
  }

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)
  const phoneVal = cleanString(contactForm.value.phone)

  if (!name || name.length > 100) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid name (up to 100 characters).'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid email address.'
    return
  }

  if (!message || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a message (up to 2000 characters).'
    return
  }

  formStatus.value = 'sending'
  formErrorMessage.value = ''

  const recipient = 'drfareedahmed@gmail.com' 
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phoneVal || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMessage.value = 'Unable to open email client automatically. Please contact us directly.'
  }
}

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${title.value} | ${category.value} in ${borough.value}, ${city.value}`,
  description: `Professional dental care services at ${title.value} located in ${borough.value}, ${city.value}. Experienced dental surgeon offering quality treatments and patient care. Book an appointment or contact us today.`,
  ogTitle: `${title.value} | ${category.value}`,
  ogDescription: `Professional dental care services at ${title.value} located in ${borough.value}, ${city.value}. Experienced dental surgeon offering quality treatments.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value}`,
  twitterDescription: `Professional dental care services at ${title.value} located in ${borough.value}, ${city.value}.`
})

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
    name: title.value
  }),
  defineWebSite({
    name: title.value
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: title.value,
    image: thumbnail.value || undefined,
    telephone: phone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: addressObj.value?.street || '',
      addressLocality: city.value,
      postalCode: addressObj.value?.postal_code || '',
      addressCountry: addressObj.value?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: latitude.value,
      longitude: longitude.value
    },
    priceRange: '$$',
    aggregateRating: reviewCount.value > 0 ? {
      '@type': 'AggregateRating',
      ratingValue: reviewRating.value,
      reviewCount: reviewCount.value
    } : undefined
  })
])
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 selection:bg-teal-100 selection:text-teal-900 font-sans antialiased" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) font-bold text-lg shadow-xs">
            <UIcon name="i-lucide-stethoscope" class="size-5" />
          </div>
          <div>
            <span class="font-bold text-lg tracking-tight text-neutral-900 block group-hover:text-(--brand) transition-colors">
              {{ title }}
            </span>
            <span class="text-xs text-neutral-500 font-medium block">
              {{ category }} • {{ borough }}
            </span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <!-- Desktop Action -->
        <div class="hidden md:flex items-center gap-3">
          <a v-if="phone" :href="`tel:${phone}`">
            <UButton color="neutral" variant="outline" icon="i-lucide-phone" size="md">
              {{ phone }}
            </UButton>
          </a>
          <a href="#contact">
            <UButton class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium shadow-xs" size="md" icon="i-lucide-calendar">
              Book Appointment
            </UButton>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMobileMenu" 
          class="md:hidden p-2 rounded-lg text-neutral-600 hover:text-neutral-900 hover:bg-neutral-100 transition-colors"
          aria-label="Toggle menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden border-b border-neutral-100 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a 
          href="#about" 
          @click="closeMobileMenu"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
        >
          About
        </a>
        <a 
          href="#services" 
          @click="closeMobileMenu"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
        >
          Services
        </a>
        <a 
          href="#hours" 
          @click="closeMobileMenu"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
        >
          Hours
        </a>
        <a 
          href="#reviews" 
          @click="closeMobileMenu"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
        >
          Reviews
        </a>
        <a 
          href="#location" 
          @click="closeMobileMenu"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
        >
          Location
        </a>
        <a 
          href="#contact" 
          @click="closeMobileMenu"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
        >
          Contact
        </a>
        <div class="pt-2 flex flex-col gap-2">
          <a v-if="phone" :href="`tel:${phone}`" class="w-full">
            <UButton color="neutral" variant="outline" icon="i-lucide-phone" block size="lg">
              Call {{ phone }}
            </UButton>
          </a>
          <a href="#contact" @click="closeMobileMenu" class="w-full">
            <UButton class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-medium" block size="lg" icon="i-lucide-calendar">
              Book Appointment
            </UButton>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-teal-50/50 to-white py-20 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>Trusted Dental Surgeon</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-neutral-900 text-balance">
                {{ title }}
              </h1>
              
              <p class="text-lg sm:text-xl text-neutral-600 max-w-2xl text-pretty">
                Providing experienced dental care, professional surgical procedures, and personalised treatments in {{ borough }}, {{ city }}.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact">
                  <UButton class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-6 py-3 text-base shadow-md" size="xl">
                    Book an Appointment
                  </UButton>
                </a>
                <a v-if="phone" :href="`tel:${phone}`">
                  <UButton color="neutral" variant="outline" size="xl" icon="i-lucide-phone">
                    Call {{ phone }}
                  </UButton>
                </a>
              </div>

              <!-- Rating badge summary -->
              <div v-if="reviewCount > 0" class="pt-6 flex items-center gap-4 border-t border-neutral-200/60 max-w-md">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <div>
                  <span class="font-bold text-neutral-900 text-base">{{ reviewRating.toFixed(1) }}</span>
                  <span class="text-neutral-500 text-sm ml-1.5">Based on {{ reviewCount }} patient reviews</span>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-xl bg-neutral-100 border border-neutral-200">
                  <img 
                    v-if="thumbnail" 
                    :src="thumbnail" 
                    :alt="title" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center bg-(--brand-soft) text-(--brand-ink) p-8 text-center">
                    <UIcon name="i-lucide-shield-plus" class="size-16 mb-3" />
                    <span class="font-semibold text-lg">Professional Dental Care</span>
                    <span class="text-sm opacity-80 mt-1">Dedicated to your dental health</span>
                  </div>
                </div>
                <!-- Floating badge -->
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-xl shadow-lg border border-neutral-100 hidden sm:flex items-center gap-3">
                  <div class="size-12 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                    <UIcon name="i-lucide-check-circle-2" class="size-6" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-500 font-medium block">Experienced Surgeon</span>
                    <span class="text-sm font-bold text-neutral-900 block">Expert Patient Care</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-neutral-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="space-y-1">
              <div class="text-neutral-500 text-xs font-semibold uppercase tracking-wider">Category</div>
              <div class="text-neutral-900 font-bold text-base sm:text-lg">{{ category }}</div>
            </div>

            <div class="space-y-1">
              <div class="text-neutral-500 text-xs font-semibold uppercase tracking-wider">Location</div>
              <div class="text-neutral-900 font-bold text-base sm:text-lg">{{ borough }}, {{ city }}</div>
            </div>

            <div class="space-y-1">
              <div class="text-neutral-500 text-xs font-semibold uppercase tracking-wider">Patient Rating</div>
              <div class="text-neutral-900 font-bold text-base sm:text-lg flex items-center justify-center gap-1">
                <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-current" />
                <span>{{ reviewRating.toFixed(1) }} / 5.0</span>
              </div>
            </div>

            <div class="space-y-1">
              <div class="text-neutral-500 text-xs font-semibold uppercase tracking-wider">Direct Contact</div>
              <div class="text-neutral-900 font-bold text-base sm:text-lg truncate">
                <a v-if="phone" :href="`tel:${phone}`" class="text-(--brand) hover:underline">{{ phone }}</a>
                <span v-else>Available</span>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <span>About The Practice</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Experienced Dental Care in {{ borough }}
              </h2>
              <p class="text-neutral-600 text-lg leading-relaxed">
                Led by Dr. Fareed Ahmed, {{ title }} is dedicated to providing professional dental surgery and consultations. Patients frequently highlight the experienced approach, reliable treatments, and comfortable surgical environment.
              </p>
              
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Experienced Dental Surgeon</h3>
                    <p class="text-sm text-neutral-600">Professional care focused on accurate diagnosis and gentle treatment.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Patient-Centric Approach</h3>
                    <p class="text-sm text-neutral-600">Personalized attention tailored to each patient's dental health needs.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Convenient Location</h3>
                    <p class="text-sm text-neutral-600">Easily accessible clinic located at Shalimar Center, Tariq Road, Karachi.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-neutral-50 rounded-2xl p-8 border border-neutral-200/80 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Practice Information</h3>
                
                <div class="space-y-4 text-sm divide-y divide-neutral-200/60">
                  <div class="flex justify-between py-3">
                    <span class="text-neutral-500 font-medium">Practice Name</span>
                    <span class="font-semibold text-neutral-900 text-right">{{ title }}</span>
                  </div>
                  <div class="flex justify-between py-3">
                    <span class="text-neutral-500 font-medium">Specialty</span>
                    <span class="font-semibold text-neutral-900 text-right">{{ category }}</span>
                  </div>
                  <div class="flex justify-between py-3">
                    <span class="text-neutral-500 font-medium">Address</span>
                    <span class="font-semibold text-neutral-900 text-right max-w-xs">{{ fullAddressStr }}</span>
                  </div>
                  <div class="flex justify-between py-3">
                    <span class="text-neutral-500 font-medium">Phone</span>
                    <span class="font-semibold text-neutral-900 text-right">
                      <a v-if="phone" :href="`tel:${phone}`" class="text-(--brand) hover:underline">{{ phone }}</a>
                      <span v-else>Contact via form</span>
                    </span>
                  </div>
                </div>

                <div class="pt-2">
                  <a href="#contact" class="block w-full">
                    <UButton class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-medium justify-center" size="lg">
                      Schedule Consultation
                    </UButton>
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              <span>Our Expertise</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Professional Dental Services
            </h2>
            <p class="text-neutral-600 text-lg">
              Comprehensive dental treatments delivered with precision and care.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Dental Consultations</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Thorough dental examinations and professional diagnoses to assess your oral health and determine the most appropriate treatment plan.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Dental Surgery</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Expert surgical procedures performed with care by Dr. Fareed Ahmed, ensuring patient comfort and successful clinical outcomes.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Oral Health Care</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Guidance and treatments aimed at maintaining long-term dental hygiene, gum health, and a bright smile.
              </p>
            </div>

          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-white border-t border-neutral-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <span>Why Patients Trust Us</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Committed to Quality Dental Health
              </h2>
              <p class="text-neutral-600 text-lg">
                Patients consistently recommend our practice for professional expertise, gentle care, and reasonable guidance.
              </p>
              <div>
                <a href="#contact">
                  <UButton class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium" size="lg">
                    Book Your Visit
                  </UButton>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              
              <div class="bg-neutral-50 p-6 rounded-2xl border border-neutral-200/60 space-y-3">
                <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="font-bold text-neutral-900 text-lg">Experienced Surgeon</h3>
                <p class="text-sm text-neutral-600">Reviewed by patients as an experienced and skilled dental surgeon.</p>
              </div>

              <div class="bg-neutral-50 p-6 rounded-2xl border border-neutral-200/60 space-y-3">
                <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-badge-percent" class="size-5" />
                </div>
                <h3 class="font-bold text-neutral-900 text-lg">Reasonable Pricing</h3>
                <p class="text-sm text-neutral-600">Noted by patients for fair and reasonable treatment costs.</p>
              </div>

              <div class="bg-neutral-50 p-6 rounded-2xl border border-neutral-200/60 space-y-3">
                <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-thumbs-up" class="size-5" />
                </div>
                <h3 class="font-bold text-neutral-900 text-lg">Amazing Results</h3>
                <p class="text-sm text-neutral-600">Consistently rated 5 stars with excellent patient satisfaction.</p>
              </div>

              <div class="bg-neutral-50 p-6 rounded-2xl border border-neutral-200/60 space-y-3">
                <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="font-bold text-neutral-900 text-lg">Accessible Location</h3>
                <p class="text-sm text-neutral-600">Centrally located on Tariq Road, Block 2 PECHS, Karachi.</p>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Ready to Take Care of Your Smile?
          </h2>
          <p class="text-teal-100 text-lg max-w-2xl mx-auto text-pretty">
            Contact Dr. Fareed Ahmed at {{ title }} to book your appointment or consultation today.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a href="#contact">
              <UButton class="bg-white text-teal-900 hover:bg-neutral-100 font-semibold px-8 py-3 text-base shadow-md" size="xl">
                Book Appointment
              </UButton>
            </a>
            <a v-if="phone" :href="`tel:${phone}`">
              <UButton color="neutral" variant="outline" class="border-white text-white hover:bg-teal-800" size="xl" icon="i-lucide-phone">
                Call {{ phone }}
              </UButton>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              <span>Patient Feedback</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Selected Reviews
            </h2>
            <p class="text-neutral-600 text-lg">
              Read what our patients have to say about their experience at {{ title }}.
            </p>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="rev in reviewsList" 
              :key="rev.id"
              class="bg-neutral-50 p-6 sm:p-8 rounded-2xl border border-neutral-200/80 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in rev.rating" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-neutral-400">{{ rev.date }}</span>
                </div>
                <p class="text-neutral-700 text-base leading-relaxed italic">
                  "{{ rev.text }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-neutral-200/60">
                <div class="size-10 rounded-full bg-teal-100 text-(--brand-ink) font-bold flex items-center justify-center text-sm shrink-0">
                  {{ rev.name.charAt(0).toUpperCase() }}
                </div>
                <div>
                  <h3 class="font-semibold text-neutral-900 text-sm">{{ rev.name }}</h3>
                  <span class="text-xs text-neutral-500">Verified Patient</span>
                </div>
              </div>
            </div>
          </div>

          <div v-else class="text-center py-12 text-neutral-500">
            No patient reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-200/60">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              <span>Schedule</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Opening Hours
            </h2>
            <p class="text-neutral-600 text-lg">
              Visit our clinic during our operating hours.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-neutral-200/80 shadow-xs overflow-hidden">
            <div class="divide-y divide-neutral-200/60">
              <div 
                v-for="day in daysOrder" 
                :key="day"
                class="flex items-center justify-between px-6 py-4 sm:px-8"
                :class="{ 'bg-(--brand-soft)/50 font-semibold': currentDayName === day }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-neutral-900">{{ day }}</span>
                  <span v-if="currentDayName === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-medium">Today</span>
                </div>
                <div>
                  <span v-if="openHours[day] && openHours[day].length > 0">
                    <span v-for="(slot, idx) in openHours[day]" :key="idx" class="text-neutral-700">
                      {{ slot }}
                    </span>
                  </span>
                  <span v-else class="text-rose-600 font-medium">Closed</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white border-t border-neutral-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <span>Find Us</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Clinic Location
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                {{ fullAddressStr }}
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="phone" class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-500 block">Phone</span>
                    <a :href="`tel:${phone}`" class="font-semibold text-neutral-900 hover:text-(--brand)">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-500 block">Area</span>
                    <span class="font-semibold text-neutral-900">{{ borough }}, {{ city }}</span>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer">
                  <UButton class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium" icon="i-lucide-navigation" size="lg">
                    Get Directions
                  </UButton>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/9 rounded-2xl overflow-hidden shadow-lg border border-neutral-200 bg-neutral-100">
                <iframe
                  :src="mapsEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-200/60">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              <span>Support</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600 text-lg">
              Find answers to common questions about visiting our dental clinic.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white p-6 rounded-2xl border border-neutral-200/80 shadow-xs">
              <summary class="flex justify-between items-center font-semibold text-neutral-900 cursor-pointer list-none">
                <span>How can I book an appointment with Dr. Fareed Ahmed?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                You can book an appointment by calling us directly at {{ phone || 'our phone number' }} or by filling out the appointment enquiry form on this page.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-neutral-200/80 shadow-xs">
              <summary class="flex justify-between items-center font-semibold text-neutral-900 cursor-pointer list-none">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                Our clinic is located at {{ fullAddressStr }}.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-neutral-200/80 shadow-xs">
              <summary class="flex justify-between items-center font-semibold text-neutral-900 cursor-pointer list-none">
                <span>What are your opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                We are open Monday through Saturday with afternoon/evening hours (typically 4:30–7:30 PM), and closed on Sundays. Please check our opening hours section above for specific daily timings.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-neutral-200/80 shadow-xs">
              <summary class="flex justify-between items-center font-semibold text-neutral-900 cursor-pointer list-none">
                <span>What dental services do you provide?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                We provide professional dental consultations, surgical procedures, and general oral healthcare services led by an experienced dental surgeon.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-neutral-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              <span>Get In Touch</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Contact & Appointments
            </h2>
            <p class="text-neutral-600 text-lg">
              Reach out to schedule your visit or send an enquiry.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-neutral-50 p-8 rounded-2xl border border-neutral-200/80 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Contact Information</h3>
                
                <div class="space-y-6">
                  <div v-if="phone" class="flex items-start gap-4">
                    <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-1">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="text-xs text-neutral-500 block font-medium">Phone Number</span>
                      <a :href="`tel:${phone}`" class="text-base font-bold text-neutral-900 hover:text-(--brand)">{{ phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-1">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="text-xs text-neutral-500 block font-medium">Clinic Address</span>
                      <span class="text-base font-bold text-neutral-900 block">{{ fullAddressStr }}</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-1">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <span class="text-xs text-neutral-500 block font-medium">Availability</span>
                      <span class="text-base font-bold text-neutral-900 block">Mon - Sat (Evening Hours)</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-neutral-50 p-8 rounded-2xl border border-neutral-200/80 shadow-xs">
                <h3 class="text-xl font-bold text-neutral-900 mb-6">Send an Enquiry</h3>

                <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                  
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-field">Website</label>
                    <input type="text" id="website-field" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="contact-name" class="block text-sm font-semibold text-neutral-900">
                        Your Name <span class="text-rose-600">*</span>
                      </label>
                      <input 
                        id="contact-name"
                        type="text" 
                        v-model="contactForm.name" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden bg-white text-neutral-900 text-sm transition-colors"
                        placeholder="Enter your full name"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="contact-email" class="block text-sm font-semibold text-neutral-900">
                        Email Address <span class="text-rose-600">*</span>
                      </label>
                      <input 
                        id="contact-email"
                        type="email" 
                        v-model="contactForm.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden bg-white text-neutral-900 text-sm transition-colors"
                        placeholder="Enter your email address"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="contact-phone" class="block text-sm font-semibold text-neutral-900">
                      Phone Number (Optional)
                    </label>
                    <input 
                      id="contact-phone"
                      type="tel" 
                      v-model="contactForm.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden bg-white text-neutral-900 text-sm transition-colors"
                      placeholder="Enter your phone number"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-message" class="block text-sm font-semibold text-neutral-900">
                      Message / Enquiry <span class="text-rose-600">*</span>
                    </label>
                    <textarea 
                      id="contact-message"
                      v-model="contactForm.message" 
                      required 
                      maxlength="2000"
                      rows="4"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden bg-white text-neutral-900 text-sm transition-colors"
                      placeholder="Describe your inquiry or requested appointment time..."
                    ></textarea>
                  </div>

                  <!-- Feedback messages -->
                  <div v-if="formStatus === 'error'" aria-live="polite" class="p-4 rounded-xl bg-rose-50 text-rose-800 text-sm font-medium border border-rose-200">
                    {{ formErrorMessage }}
                  </div>

                  <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 rounded-xl bg-teal-50 text-teal-900 text-sm font-medium border border-teal-200">
                    Your email app should have opened with your message ready. If it did not, please call us directly at {{ phone || 'our clinic' }}.
                  </div>

                  <div>
                    <button 
                      type="submit" 
                      class="w-full h-12 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-md transition-colors flex items-center justify-center gap-2 cursor-pointer disabled:opacity-50"
                      :disabled="formStatus === 'sending'"
                    >
                      <UIcon name="i-lucide-send" class="size-5" />
                      <span>Send Message</span>
                    </button>
                    <p class="text-xs text-neutral-500 text-center mt-3">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                </form>
              </div>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          
          <div class="space-y-4">
            <span class="font-bold text-lg text-white block">{{ title }}</span>
            <p class="text-sm text-neutral-400 leading-relaxed">
              Experienced dental care and professional surgical treatments in {{ borough }}, {{ city }}.
            </p>
          </div>

          <div class="space-y-4">
            <span class="font-semibold text-white text-sm block tracking-wider uppercase">Quick Links</span>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <span class="font-semibold text-white text-sm block tracking-wider uppercase">Contact Info</span>
            <ul class="space-y-2 text-sm">
              <li v-if="phone">Phone: <a :href="`tel:${phone}`" class="text-white hover:underline">{{ phone }}</a></li>
              <li>Address: {{ fullAddressStr }}</li>
            </ul>
          </div>

          <div class="space-y-4">
            <span class="font-semibold text-white text-sm block tracking-wider uppercase">Availability</span>
            <p class="text-sm">Monday – Saturday (Afternoon & Evening)</p>
            <p class="text-sm">Sunday: Closed</p>
          </div>

        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p>{{ category }} in {{ city }}</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a v-if="phone" :href="`tel:${phone}`" class="flex-1">
        <UButton color="neutral" variant="outline" icon="i-lucide-phone" block size="lg">
          Call Now
        </UButton>
      </a>
      <a href="#contact" class="flex-1">
        <UButton class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-medium" block size="lg" icon="i-lucide-calendar">
          Book Appointment
        </UButton>
      </a>
    </div>

  </div>
</template>
