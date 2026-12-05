<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {})

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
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

const bizTitle = computed(() => cleanString(b.value?.title) || 'Bloom Decor')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Event Planner')
const bizPhone = computed(() => cleanString(b.value?.phone) || '+92 348 5919059')
const bizAddress = computed(() => cleanString(b.value?.address) || 'Soan Gardens Block C, Islamabad')
const bizRating = computed(() => safeNumber(b.value?.review_rating) || 4.7)
const bizReviewCount = computed(() => safeNumber(b.value?.review_count) || 19)
const bizThumbnail = computed(() => cleanString(b.value?.thumbnail))
const bizImages = computed(() => safeArray<string>(b.value?.images))
const bizReviews = computed(() => safeArray<any>(b.value?.user_reviews))

const allGalleryImages = computed(() => {
  const imgs: string[] = []
  if (bizThumbnail.value) imgs.push(bizThumbnail.value)
  for (const img of bizImages.value) {
    if (img && !imgs.includes(img)) imgs.push(img)
  }
  for (const rev of bizReviews.value) {
    if (Array.isArray(rev?.Images)) {
      for (const rImg of rev.Images) {
        if (rImg && !imgs.includes(rImg)) imgs.push(rImg)
      }
    }
  }
  return imgs.slice(0, 9)
})

const mobileMenuOpen = ref(false)

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (form.value.website) {
    formStatus.value = 'success'
    formMessage.value = 'Your message has been received successfully.'
    return
  }

  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const phone = form.value.phone.trim()
  const message = form.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields (Name, Email, Message).'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'info@bloomdecor.example' // safe fallback or empty
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formMessage.value = 'Your email application should have opened with your message ready to send.'
  } catch (e) {
    formStatus.value = 'error'
    formMessage.value = 'Unable to open email client automatically. Please contact us directly.'
  }
}

const currentDayOfWeek = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    currentDayOfWeek.value = formatter.format(new Date())
  } catch (e) {
    currentDayOfWeek.value = days[new Date().getDay()]
  }
})

const metaTitle = computed(() => `${bizTitle.value} | ${bizCategory.value} in Islamabad`)
const metaDescription = computed(() => `Professional event planning and decoration services in Islamabad. Specializing in birthdays, celebrations, and custom balloon setups with top-rated customer satisfaction.`)

useSeoMeta({
  title: metaTitle,
  description: metaDescription,
  ogTitle: metaTitle,
  ogDescription: metaDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle,
  twitterDescription: metaDescription,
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
  defineLocalBusiness({
    '@type': 'EventVenue',
    name: bizTitle,
    image: bizThumbnail,
    telephone: bizPhone,
    address: {
      '@type': 'PostalAddress',
      streetAddress: 'Bolan Road, Soan Ave, Block C',
      addressLocality: 'Islamabad',
      postalCode: '45700',
      addressCountry: 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: 33.5644155,
      longitude: 73.1489238
    },
    priceRange: '$$',
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: bizRating,
      reviewCount: bizReviewCount
    }
  })
])
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-800 font-sans antialiased selection:bg-pink-100 selection:text-pink-900 [--brand:#db2777] [--brand-dark:#be185d] [--brand-soft:#fdf2f8] [--brand-ink:#9d174d]">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-stone-900 focus:shadow-md focus:rounded-lg">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-xl group-hover:scale-105 transition-transform">
            B
          </div>
          <div>
            <span class="font-serif text-xl font-bold tracking-tight text-stone-900 block">{{ bizTitle }}</span>
            <span class="text-xs uppercase tracking-widest text-stone-500 font-medium">{{ bizCategory }}</span>
          </div>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 text-stone-700 hover:text-(--brand) text-sm font-semibold transition-colors">
            <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
            <span>{{ bizPhone }}</span>
          </a>
          <UButton :to="`tel:${bizPhone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl px-5 py-2.5 shadow-xs">
            Book Celebration
          </UButton>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 rounded-xl text-stone-700 hover:bg-stone-100 focus:outline-hidden"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-stone-700 font-medium hover:text-(--brand)">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-stone-700 font-medium hover:text-(--brand)">Services</a>
        <a href="#gallery" @click="mobileMenuOpen = false" class="block py-2 text-stone-700 font-medium hover:text-(--brand)">Gallery</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-stone-700 font-medium hover:text-(--brand)">Reviews</a>
        <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-stone-700 font-medium hover:text-(--brand)">Contact</a>
        <div class="pt-4 border-t border-stone-100 flex flex-col gap-3">
          <a :href="`tel:${bizPhone}`" class="flex items-center justify-center gap-2 py-3 bg-(--brand-soft) text-(--brand-ink) font-semibold rounded-xl">
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>Call {{ bizPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-16 pb-24 md:py-32 overflow-hidden bg-(--brand-soft)/30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-8 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="w-4 h-4" />
                <span>Premier Event Styling & Decor in Islamabad</span>
              </div>
              
              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 leading-[1.15] text-balance">
                Creating Unforgettable Moments for Your Special Occasions
              </h1>

              <p class="text-lg text-stone-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                From elegant birthday setups to bespoke celebrations, {{ bizTitle }} brings your vision to life with exceptional attention to detail, creativity, and professional care.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium shadow-md transition-all">
                  <span>Enquire Now</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
                <a href="#gallery" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl bg-white hover:bg-stone-50 text-stone-800 font-medium border border-stone-200 transition-all">
                  <span>View Our Work</span>
                </a>
              </div>

              <div class="pt-6 border-t border-stone-200/60 flex items-center justify-center lg:justify-start gap-8">
                <div>
                  <div class="flex items-center gap-1.5 text-amber-500 justify-center lg:justify-start">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400 text-amber-400" />
                  </div>
                  <p class="text-xs font-medium text-stone-600 mt-1">
                    <strong class="text-stone-900 font-bold">{{ bizRating }}</strong> rating from <strong class="text-stone-900 font-bold">{{ bizReviewCount }}</strong> Google reviews
                  </p>
                </div>
                <div class="h-8 w-px bg-stone-200"></div>
                <div>
                  <div class="flex items-center gap-1.5 text-stone-900 font-bold justify-center lg:justify-start">
                    <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-(--brand)" />
                    <span>Islamabad</span>
                  </div>
                  <p class="text-xs font-medium text-stone-600 mt-1">Serving Soan Ave & Surroundings</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl bg-stone-100 border-4 border-white">
                  <img 
                    v-if="bizThumbnail" 
                    :src="bizThumbnail" 
                    :alt="bizTitle"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-party-popper" class="w-16 h-16 mb-4" />
                    <span class="font-serif text-2xl font-bold">{{ bizTitle }}</span>
                  </div>
                </div>
                <div class="absolute -bottom-6 -left-6 bg-white p-5 rounded-2xl shadow-xl border border-stone-100 hidden sm:block max-w-xs">
                  <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-check-circle-2" class="w-5 h-5" />
                    </div>
                    <div>
                      <p class="text-xs font-bold text-stone-900">Short-Notice Ready</p>
                      <p class="text-xs text-stone-500">Flexible planning for urgent event needs</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-stone-100 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider text-stone-400 font-semibold">Service Type</p>
              <p class="text-base font-bold text-stone-900">{{ bizCategory }}</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider text-stone-400 font-semibold">Customer Rating</p>
              <p class="text-base font-bold text-stone-900 flex items-center justify-center gap-1">
                <span>{{ bizRating }} / 5.0</span>
                <UIcon name="i-lucide-star" class="w-4 h-4 fill-amber-400 text-amber-400 inline" />
              </p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider text-stone-400 font-semibold">Location</p>
              <p class="text-base font-bold text-stone-900">Islamabad, PK</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider text-stone-400 font-semibold">Availability</p>
              <p class="text-base font-bold text-emerald-600">Open 24 Hours</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-stone-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                About Our Studio
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Crafting Elegance and Joy for Every Milestone
              </h2>
              <p class="text-stone-600 leading-relaxed text-base">
                {{ bizTitle }} is a premier event planning and decoration service based in Islamabad. Whether you are hosting a child's milestone birthday, a traditional Aqiqah, or an intimate family celebration, our experienced team ensures your venue looks stunning and perfectly tailored to your theme.
              </p>
              <p class="text-stone-600 leading-relaxed text-base">
                Praised for our exceptional flexibility and attention to detail, we take pride in delivering breathtaking backdrops, balloon artistry, and complete event coordination with professionalism and care.
              </p>

              <div class="grid grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3 p-4 bg-white rounded-2xl border border-stone-100 shadow-xs">
                  <div class="w-8 h-8 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-clock" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-stone-900">Short Notice Support</h3>
                    <p class="text-xs text-stone-500 mt-1">Capable of arranging complete setups on tight schedules.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3 p-4 bg-white rounded-2xl border border-stone-100 shadow-xs">
                  <div class="w-8 h-8 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-heart" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-stone-900">Bespoke Design</h3>
                    <p class="text-xs text-stone-500 mt-1">Customized themes, color palettes, and personalized backdrops.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="aspect-4/5 rounded-2xl overflow-hidden shadow-lg bg-stone-100">
                    <img 
                      v-if="allGalleryImages[0]" 
                      :src="allGalleryImages[0]" 
                      alt="Event decoration example" 
                      class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                    />
                    <div v-else class="w-full h-full bg-stone-200 flex items-center justify-center text-stone-400">Decoration</div>
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="aspect-4/5 rounded-2xl overflow-hidden shadow-lg bg-stone-100">
                    <img 
                      v-if="allGalleryImages[1] || allGalleryImages[0]" 
                      :src="allGalleryImages[1] || allGalleryImages[0]" 
                      alt="Celebration setup" 
                      class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                    />
                    <div v-else class="w-full h-full bg-stone-200 flex items-center justify-center text-stone-400">Setup</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings -->
      <section id="services" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-xs uppercase tracking-wider text-(--brand-ink) font-semibold px-3 py-1 bg-(--brand-soft) rounded-full">Our Expertise</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Specialized Event Services</h2>
            <p class="text-stone-600">Tailored decor and planning solutions designed to make your special occasions truly memorable.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-3xl bg-stone-50 border border-stone-100 hover:border-stone-200 transition-all space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center text-xl font-bold">
                <UIcon name="i-lucide-party-popper" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900 font-serif">Birthday Parties</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Stunning themed decor for children and adult birthdays, featuring custom balloon setups, butterfly or character themes, and personalized backdrops.
              </p>
            </div>

            <div class="p-8 rounded-3xl bg-stone-50 border border-stone-100 hover:border-stone-200 transition-all space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center text-xl font-bold">
                <UIcon name="i-lucide-sparkles" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900 font-serif">Aqiqah & Family Milestones</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Elegant, sophisticated styling for religious and family celebrations, creating a warm, welcoming, and refined atmosphere for your guests.
              </p>
            </div>

            <div class="p-8 rounded-3xl bg-stone-50 border border-stone-100 hover:border-stone-200 transition-all space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center text-xl font-bold">
                <UIcon name="i-lucide-calendar-clock" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900 font-serif">Short-Notice Events</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Need last-minute arrangements? Our team excels at quick turnarounds, taking full responsibility to deliver breathtaking setups on time.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="allGalleryImages.length >= 3" id="gallery" class="py-24 bg-stone-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-xs uppercase tracking-wider text-(--brand-ink) font-semibold px-3 py-1 bg-(--brand-soft) rounded-full">Visual Showcase</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Moments We've Styled</h2>
            <p class="text-stone-600">A glimpse into recent decoration setups crafted with precision and passion.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in allGalleryImages" 
              :key="idx"
              class="aspect-square rounded-2xl overflow-hidden shadow-md bg-stone-100 group relative"
            >
              <img 
                :src="img" 
                :alt="`${bizTitle} decoration example ${idx + 1}`"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-stone-900/20 opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-6">
                <span class="text-white text-xs font-medium tracking-wide uppercase bg-black/40 backdrop-blur-xs px-3 py-1 rounded-full">
                  Verified Setup
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs uppercase tracking-wider text-(--brand-ink) font-semibold px-3 py-1 bg-(--brand-soft) rounded-full">Why Choose Us</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Trusted by Families Across Islamabad
              </h2>
              <p class="text-stone-600 leading-relaxed">
                Our clients consistently praise our professionalism, reasonable pricing, and ability to deliver stunning results even on short notice.
              </p>
              <div>
                <a href="#contact" class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium shadow-sm transition-all">
                  <span>Book Your Event</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-2xl bg-stone-50 border border-stone-100 space-y-3">
                <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-shield-check" class="w-5 h-5" />
                </div>
                <h3 class="font-bold text-stone-900 text-lg">Professionalism</h3>
                <p class="text-stone-600 text-sm">Reviewers highlight our reliable communication and dedicated management from start to finish.</p>
              </div>

              <div class="p-6 rounded-2xl bg-stone-50 border border-stone-100 space-y-3">
                <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-tag" class="w-5 h-5" />
                </div>
                <h3 class="font-bold text-stone-900 text-lg">Reasonable Pricing</h3>
                <p class="text-stone-600 text-sm">Exceptional quality and elaborate decoration packages offered at highly competitive rates.</p>
              </div>

              <div class="p-6 rounded-2xl bg-stone-50 border border-stone-100 space-y-3">
                <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-clock" class="w-5 h-5" />
                </div>
                <h3 class="font-bold text-stone-900 text-lg">Flexibility</h3>
                <p class="text-stone-600 text-sm">Proven capability to arrange complete setups on very short notice without compromising quality.</p>
              </div>

              <div class="p-6 rounded-2xl bg-stone-50 border border-stone-100 space-y-3">
                <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-smile" class="w-5 h-5" />
                </div>
                <h3 class="font-bold text-stone-900 text-lg">Friendly Service</h3>
                <p class="text-stone-600 text-sm">A warm, approachable team dedicated to making your celebration extra special and stress-free.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand-soft)">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
            Ready to Make Your Next Event Extraordinary?
          </h2>
          <p class="text-stone-600 max-w-2xl mx-auto text-base">
            Contact {{ bizTitle }} today to discuss your theme, date, and decoration requirements.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a :href="`tel:${bizPhone}`" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium shadow-md transition-all">
              <UIcon name="i-lucide-phone" class="w-4 h-4" />
              <span>Call {{ bizPhone }}</span>
            </a>
            <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl bg-white hover:bg-stone-50 text-stone-900 font-medium border border-stone-200 transition-all">
              <span>Send Enquiry</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Customer Reviews -->
      <section id="reviews" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-xs uppercase tracking-wider text-(--brand-ink) font-semibold px-3 py-1 bg-(--brand-soft) rounded-full">Testimonials</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Selected Reviews</h2>
            <p class="text-stone-600">See what our clients have to say about their experience with {{ bizTitle }}.</p>
          </div>

          <div v-if="bizReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(rev, idx) in bizReviews.slice(0, 6)" 
              :key="idx"
              class="p-8 rounded-3xl bg-stone-50 border border-stone-100 flex flex-col justify-between space-y-6"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400 text-amber-400" />
                  </div>
                  <span class="text-xs text-stone-400 font-medium">{{ rev.When || 'Recent' }}</span>
                </div>
                <p class="text-stone-700 text-sm leading-relaxed italic">
                  "{{ rev.text_original || rev.Description }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-stone-200/60">
                <div class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center shrink-0 overflow-hidden">
                  <img v-if="rev.ProfilePicture" :src="rev.ProfilePicture" :alt="rev.Name" class="w-full h-full object-cover" referrerpolicy="no-referrer" />
                  <span v-else>{{ rev.Name ? rev.Name.charAt(0) : 'U' }}</span>
                </div>
                <div>
                  <p class="text-sm font-bold text-stone-900">{{ rev.Name || 'Verified Customer' }}</p>
                  <p class="text-xs text-stone-500">Google Review</p>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-stone-500">
            <p>No reviews available at the moment.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section class="py-24 bg-stone-50/50 border-y border-stone-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-xs uppercase tracking-wider text-(--brand-ink) font-semibold px-3 py-1 bg-(--brand-soft) rounded-full">Schedule</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Opening Hours</h2>
            <p class="text-stone-600">Available to serve your celebration needs throughout the week.</p>
          </div>

          <div class="bg-white rounded-3xl p-8 shadow-xs border border-stone-100 max-w-xl mx-auto space-y-4">
            <div 
              v-for="(hours, day) in (b?.open_hours || {Monday:['Open 24 hours'], Tuesday:['Open 24 hours'], Wednesday:['Open 24 hours'], Thursday:['Open 24 hours'], Friday:['Open 24 hours'], Saturday:['Open 24 hours'], Sunday:['Open 24 hours']})" 
              :key="day"
              class="flex items-center justify-between py-3 border-b border-stone-100 last:border-none"
              :class="{ 'font-bold text-(--brand)': day === currentDayOfWeek }"
            >
              <span class="text-stone-700 flex items-center gap-2">
                <span>{{ day }}</span>
                <span v-if="day === currentDayOfWeek" class="text-[10px] uppercase bg-(--brand-soft) text-(--brand-ink) px-2 py-0.5 rounded-full">Today</span>
              </span>
              <span class="text-stone-900 font-medium">{{ Array.isArray(hours) ? hours.join(', ') : hours }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs uppercase tracking-wider text-(--brand-ink) font-semibold px-3 py-1 bg-(--brand-soft) rounded-full">Find Us</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Location & Visit</h2>
              <p class="text-stone-600 leading-relaxed">
                Conveniently located in Islamabad, serving Soan Ave, Soan Gardens, and surrounding areas.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-stone-900">Address</h3>
                    <p class="text-stone-600 text-sm mt-0.5">{{ bizAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-stone-900">Phone</h3>
                    <a :href="`tel:${bizPhone}`" class="text-(--brand) hover:underline text-sm font-medium mt-0.5 block">{{ bizPhone }}</a>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/9 rounded-3xl overflow-hidden shadow-lg border border-stone-200 bg-stone-100">
                <iframe
                  title="Google Maps Location"
                  src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3324.5!2d73.1489!3d33.5644!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zMzPCsDMzJzUxLjkiTiA3M8KwMDgnNTYuMSJF!5e0!3m2!1sen!2s!4v1600000000000!5m2!1sen!2s"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-stone-50/50 border-t border-stone-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs uppercase tracking-wider text-(--brand-ink) font-semibold px-3 py-1 bg-(--brand-soft) rounded-full">Get In Touch</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Let's Plan Your Celebration</h2>
              <p class="text-stone-600 leading-relaxed">
                Have questions or ready to book your event decoration? Reach out directly via phone or send us a message through the form.
              </p>

              <div class="space-y-4 pt-4">
                <a :href="`tel:${bizPhone}`" class="flex items-center gap-4 p-4 rounded-2xl bg-white border border-stone-100 shadow-xs hover:border-(--brand) transition-colors">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <p class="text-xs text-stone-500 font-medium">Call Us Directly</p>
                    <p class="text-stone-900 font-bold text-sm">{{ bizPhone }}</p>
                  </div>
                </a>

                <div class="flex items-center gap-4 p-4 rounded-2xl bg-white border border-stone-100 shadow-xs">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <p class="text-xs text-stone-500 font-medium">Location</p>
                    <p class="text-stone-900 font-bold text-sm">{{ bizAddress }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white rounded-3xl p-8 sm:p-10 shadow-lg border border-stone-100">
                <h3 class="font-serif text-2xl font-bold text-stone-900 mb-2">Send an Enquiry</h3>
                <p class="text-stone-500 text-sm mb-6">Fill out the details below to prepare your message.</p>

                <form @submit.prevent="handleContactSubmit" class="space-y-5" novalidate>
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div>
                    <label for="name" class="block text-xs font-semibold uppercase tracking-wider text-stone-700 mb-1.5">Your Name *</label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="form.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-stone-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900 text-sm"
                      placeholder="Enter your name"
                    />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div>
                      <label for="email" class="block text-xs font-semibold uppercase tracking-wider text-stone-700 mb-1.5">Email Address *</label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="form.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-stone-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900 text-sm"
                        placeholder="you@example.com"
                      />
                    </div>
                    <div>
                      <label for="phone" class="block text-xs font-semibold uppercase tracking-wider text-stone-700 mb-1.5">Phone Number (Optional)</label>
                      <input 
                        type="tel" 
                        id="phone" 
                        v-model="form.phone" 
                        maxlength="30"
                        autocomplete="tel"
                        class="w-full px-4 py-3 rounded-xl border border-stone-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900 text-sm"
                        placeholder="+92 ..."
                      />
                    </div>
                  </div>

                  <div>
                    <label for="message" class="block text-xs font-semibold uppercase tracking-wider text-stone-700 mb-1.5">Event Details & Message *</label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-stone-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900 text-sm"
                      placeholder="Tell us about your event date, theme, and decoration requirements..."
                    ></textarea>
                  </div>

                  <div v-if="formMessage" aria-live="polite" class="p-4 rounded-xl text-sm font-medium" :class="formStatus === 'error' ? 'bg-rose-50 text-rose-700 border border-rose-200' : 'bg-emerald-50 text-emerald-700 border border-emerald-200'">
                    {{ formMessage }}
                  </div>

                  <div>
                    <button 
                      type="submit" 
                      class="w-full py-4 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium shadow-md transition-all flex items-center justify-center gap-2"
                    >
                      <span>Prepare Message in Email App</span>
                      <UIcon name="i-lucide-send" class="w-4 h-4" />
                    </button>
                    <p class="text-[11px] text-stone-400 text-center mt-2">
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
    <footer class="bg-stone-900 text-stone-300 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
          <div class="space-y-4 md:col-span-2">
            <span class="font-serif text-2xl font-bold text-white block">{{ bizTitle }}</span>
            <p class="text-stone-400 text-sm max-w-md leading-relaxed">
              Professional event planning and bespoke decoration services in Islamabad. Creating stunning balloon setups, butterfly themes, and memorable experiences for your milestones.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs uppercase tracking-wider font-semibold text-white">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs uppercase tracking-wider font-semibold text-white">Contact Info</h4>
            <p class="text-sm text-stone-400">{{ bizAddress }}</p>
            <p class="text-sm">
              <a :href="`tel:${bizPhone}`" class="text-white hover:underline font-medium">{{ bizPhone }}</a>
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ bizTitle }}. All rights reserved.</p>
          <p>Professional Event Planning Services in Islamabad</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-stone-200 p-4 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a 
        :href="`tel:${bizPhone}`" 
        class="flex-1 py-3 px-4 rounded-xl bg-stone-100 text-stone-900 font-semibold text-sm flex items-center justify-center gap-2"
      >
        <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 py-3 px-4 rounded-xl bg-(--brand) text-white font-semibold text-sm flex items-center justify-center gap-2 shadow-sm"
      >
        <UIcon name="i-lucide-calendar" class="w-4 h-4" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
