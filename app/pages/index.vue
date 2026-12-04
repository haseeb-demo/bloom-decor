<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Bloom Decor",
  category: "Event planner",
  address: "Bolan Road, Soan Ave, Block C Islamabad, 45700, Pakistan",
  phone: "+92 348 5919059",
  rating: 4.7,
  review_count: 19,
  reviews_per_rating: { "1": 1, "2": 0, "3": 1, "4": 0, "5": 17 },
  latitude: 33.564415499999996,
  longitude: 73.14892379999999,
  place_id: "ChIJ6ydBZ8b7YGMR4I-JNnFpVjc",
  link: "https://www.google.com/maps/place/Bloom+Decor/data=!4m7!3m6!1s0x6360fbc6674127eb:0x3756697136898fe0!8m2!3d33.5644155!4d73.1489238!16s%2Fg%2F11z59kp1qr!19sChIJ6ydBZ8b7YGMR4I-JNnFpVjc?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLe8nt3-COBPdfc9TiRXJxWDGfYfg445AwA9l2PBmZ0DwJ3bPLncWY0620baCvxn_aabLm18UmT9X0wdwHbmnkOaUZXZBPOLSj3lhteLMouXPkpw9v36lHwL8aCfCb7oTIbPgtsXnvUwrQwD=w1200-k-no",
  reviews: [
    { name: "Zubair Khan", rating: 5, date: "August 2026", text: "We had a wonderful experience with Bloom Events Decor for our daughter Miral’s first birthday. What impressed us the most was their professionalism and flexibility — we contacted them just 3–4 hours before the event, and despite the very short notice, they took full responsibility and managed to arrange and complete the entire decoration beautifully and on time.", avatar: "https://lh3.googleusercontent.com/a/ACg8ocJengh7pouAJgvQxH9vvu9XTyfoxW5e0mi-FvZjQdzzGaCo-w=s120-c-rp-mo-br100" },
    { name: "Aqib Ali TaiYs", rating: 5, date: "July 2026", text: "It was a great and professional service from the team and also have the reasonable prices as well. Highly recommended for birthday decorations and other parties.", avatar: "https://lh3.googleusercontent.com/a-/ALV-UjXh8Y9cy1eSzs8KAFOHWWTcrKTTOd4sjVuq4V2KBgrVG4-HSb0=s120-c-rp-mo-br100" },
    { name: "Benish Azhar", rating: 5, date: "September 2026", text: "Beautiful decoration for our son’s Aqiqah! Everything looked elegant and exactly what we wanted. The team were friendly, professional and did an amazing job. Highly recommend Bloom Events Decor!", avatar: "https://lh3.googleusercontent.com/a/ACg8ocI7aZOWJFdmKqzaRVgLYPhNFjjx999I5Es1a7ifSdW_FlbdRw=s120-c-rp-mo-br100" },
    { name: "Swaira Atta", rating: 5, date: "October 2026", text: "We have planned on short notice and they have done super job 👏 from my side highly recommended 👍", avatar: "https://lh3.googleusercontent.com/a/ACg8ocIIJCHxx2CwzLDxiAqn95KUq34TEmcmYl9JK_t3pw0y9ATIZQ=s120-c-rp-mo-br100" },
    { name: "Nimo Khan", rating: 5, date: "July 2026", text: "We loved the birthday decor—it exceeded our expectations. Great quality, affordable prices, and excellent service from start to finish.", avatar: "https://lh3.googleusercontent.com/a/ACg8ocKOVNzaIC1_Hb0UQPBRQe6grNIp645lgqbDW0EaF5wUp3D_cw=s120-c-rp-mo-br100" }
  ]
}

useSeoMeta({
  title: `${business.title} | Event Planner in Islamabad`,
  description: `Bloom Decor provides professional and flexible event planning and decoration services in Islamabad. Highly rated for birthday and party setups with attention to detail.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const theme = {
  '--brand': '#e11d48',
  '--brand-dark': '#be123c',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}

const isMenuOpen = ref(false)
const navLinks = [
  { label: 'Home', href: '#home' },
  { label: 'About', href: '#about' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Contact', href: '#contact' }
]

const formatPhone = (phone: string) => phone.replace(/\s+/g, '')
</script>

<template>
  <div :style="theme" class="min-h-dvh bg-white font-sans text-stone-900">
    <header class="sticky top-0 z-50 border-b border-stone-200 bg-white/95 backdrop-blur-sm">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Global">
        <a href="#home" class="text-xl font-bold tracking-tight text-stone-950">{{ business.title }}</a>
        <div class="hidden items-center gap-6 md:flex">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium hover:text-(--brand-ink)">{{ link.label }}</a>
          <a :href="`tel:${formatPhone(business.phone)}`" class="rounded-full bg-(--brand) px-4 py-2 text-sm font-semibold text-white transition hover:bg-(--brand-dark)">Call Now</a>
        </div>
        <button class="md:hidden" @click="isMenuOpen = !isMenuOpen" aria-label="Menu" :aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="isMenuOpen" class="border-b border-stone-200 bg-white p-4 md:hidden">
        <a v-for="link in navLinks" :key="link.href" :href="link.href" class="block py-2 text-base font-medium" @click="isMenuOpen = false">{{ link.label }}</a>
      </div>
    </header>

    <main>
      <section id="home" class="mx-auto max-w-7xl px-4 py-16 lg:py-24">
        <div class="grid items-center gap-12 lg:grid-cols-2">
          <div>
            <h1 class="text-5xl font-extrabold tracking-tighter text-stone-950 lg:text-6xl">{{ business.title }}</h1>
            <p class="mt-6 text-xl text-stone-600">Professional event planning and stunning decoration services in Islamabad, specializing in birthdays, parties, and special celebrations.</p>
            <div class="mt-8 flex items-center gap-4">
              <a :href="`tel:${formatPhone(business.phone)}`" class="rounded-full bg-(--brand) px-8 py-3 font-semibold text-white transition hover:bg-(--brand-dark)">Call Now</a>
              <a :href="business.link" target="_blank" rel="noopener noreferrer" class="font-medium text-stone-600 hover:text-stone-900">Get Directions →</a>
            </div>
            <div class="mt-8 flex items-center gap-2 text-stone-900">
              <UIcon name="i-lucide-star" class="size-5 fill-(--brand) text-(--brand)" />
              <span class="font-bold">{{ business.rating }}</span>
              <span class="text-stone-500">· {{ business.review_count }} reviews on Google</span>
            </div>
          </div>
          <img :src="business.thumbnail" alt="Bloom Decor - Event Planner" class="aspect-video w-full rounded-2xl object-cover shadow-xl" loading="eager" fetchpriority="high" referrerpolicy="no-referrer" />
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-16">
        <div class="mx-auto max-w-3xl px-4 text-center">
          <h2 class="text-3xl font-bold tracking-tight text-stone-950">About Our Service</h2>
          <p class="mt-6 text-lg leading-relaxed text-stone-700">Bloom Decor provides exceptional event decoration services tailored to your vision. We take full responsibility for managing decorations with great attention to detail, flexibility, and professionalism—even for short-notice events. Our goal is to make every celebration extra special, elegant, and memorable.</p>
        </div>
      </section>

      <section id="reviews" class="mx-auto max-w-7xl px-4 py-16">
        <h2 class="text-3xl font-bold tracking-tight text-stone-950">Selected Reviews</h2>
        <div class="mt-12 grid gap-8 md:grid-cols-2 lg:grid-cols-3">
          <div v-for="review in business.reviews" :key="review.name" class="rounded-xl border border-stone-200 bg-white p-6 shadow-sm">
            <div class="flex items-center gap-4">
              <UAvatar :src="review.avatar" :alt="review.name" size="lg" />
              <div>
                <p class="font-semibold">{{ review.name }}</p>
                <div class="flex items-center gap-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-4', i <= review.rating ? 'fill-(--brand) text-(--brand)' : 'text-stone-300']" />
                </div>
              </div>
            </div>
            <p class="mt-4 text-sm leading-relaxed text-stone-600 whitespace-pre-line">{{ review.text }}</p>
            <p class="mt-4 text-xs text-stone-400">{{ review.date }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="mx-auto max-w-7xl px-4 py-16">
        <div class="rounded-2xl bg-stone-900 p-8 text-white lg:p-12">
          <h2 class="text-3xl font-bold">Visit or Contact Us</h2>
          <div class="mt-8 grid gap-8 md:grid-cols-2">
            <div>
              <p class="flex items-center gap-3 text-lg"><UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" /> {{ business.address }}</p>
              <p class="mt-4 flex items-center gap-3 text-lg"><UIcon name="i-lucide-phone" class="size-6 text-(--brand)" /> {{ business.phone }}</p>
              <a :href="business.link" target="_blank" rel="noopener noreferrer" class="mt-8 inline-block rounded-full bg-(--brand) px-6 py-3 font-semibold transition hover:bg-(--brand-dark)">Get Directions</a>
            </div>
            <div class="h-64 overflow-hidden rounded-xl">
              <iframe :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`" width="100%" height="100%" title="Map showing Bloom Decor" loading="lazy" referrerpolicy="no-referrer-when-downgrade" class="border-0"></iframe>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="border-t border-stone-200 bg-stone-50 py-12 text-center text-sm text-stone-600">
      <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
    </footer>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
