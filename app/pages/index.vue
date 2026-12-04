<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const business = {
  title: "New Lahore Catering & Party Decorators",
  category: "Event planner",
  categories: [
    "Event planner",
    "Catering food and drink supplier",
    "Lighting store",
    "Party planner",
    "Tent rental service"
  ],
  address: "Shop#3, New Lahore Catering & Party Decorators, Al Farooq Plaza, G-10 Markaz G 10 Markaz G-10, Islamabad, 44000, Pakistan",
  complete_address: {
    borough: "G-10 Markaz",
    street: "Shop#3, Al Farooq Plaza",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  open_hours: {
    Monday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Friday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"]
  },
  phone: "+92 335 8412711",
  review_count: 18,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 18 },
  latitude: 33.678030299999996,
  longitude: 73.01680879999999,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcOeakzPqO4ajkeWeA4VTYJBxn63o_-In_252Y77Eh9SxqHRkPNLPG27hLIkHvuVO_qxGqODW7Ltm8ZnsKgLgL7le3E24VR9usHpUsO2_x3Y93AF9YX08LksdwpnGjgRsE1ZeqSBQ=w1200-k-no",
  timezone: "Asia/Karachi",
  place_id: "ChIJd5wVcpu_3zgR5ltsKRjqtCM",
  user_reviews: [
    {
      Name: "HUZAIFA ASLAM",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKV5SZ9y3j_NLk8eLcKEdh_Pa89FOfP64ZMJLrTW6nQ8SHaHg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Wonderful taste and smell. Highly recommended Sindhi Biryani",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLffMzSWCM1YyAMvB5qb8tscxiaVjooP14_-K4ao6PUDP0IEQguqnfmN9wDh4dK16L6EuqSnWiupV7AcpUoXOgKSqhLEKgt06Ku7FpN1YjHzhQI-we3d8E1d5ELWgFfQrjT5EePlVw=k-no"
      ],
      published_at: "2024-02-11T06:50:21.33776Z"
    },
    {
      Name: "HJ Reviews",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXGqbTRvXMChmpN6ryqOmhwsiSNgpYWfOK4Ox7EUjrG-ryFwrw=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Best catering services. I've been using their services and ordering daigs from last 5 to 6 years, their taste is awsome and they always keep customer preferences in mind. Their pulao, biriani and chicken qorma is best. Beside that, their quality catering service is also an add on. USMAN bhai is always very cooperative and always extended special discounted rates.",
      Images: null,
      published_at: "2024-12-14T18:50:27.913598Z"
    },
    {
      Name: "Shanza Arshad",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVgcKnMsgYV76gnjCh6HL7XrN6zLNu21rkamNvpJHGecwWHTIJw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Our Mehndi event was arranged by them last night and everything turned out so good. Their puri channy halwa and the best was qorma. Everything was well managed ✨",
      Images: null,
      published_at: "2025-01-29T04:57:18.285623Z"
    },
    {
      Name: "Jawad Hussain",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIWBQwGR2CU89wjH5CcyUW1f9P7cg5668xdQyiUSD7p-kc-6g=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Professional people with competent staff and efficient management. Reputed name in catering and decoration field.",
      Images: null,
      published_at: "2026-01-23T05:26:11.265528Z"
    },
    {
      Name: "Wali Ch",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXGhdA2c-jKvNglpJePGIqjgmeC8kO-bPpYM5ptarpILuoQ2df-vA=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Great place to rent items for wedding events including catering services and much more and at affordable prices\n\nHighly recommend 🙌👍",
      Images: null,
      published_at: "2023-09-20T12:50:06.835189Z"
    }
  ]
}

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: "New Lahore Catering & Party Decorators | Event Planner in Islamabad",
  description: "Premier event planning, catering food supplies, lighting, party planning, and tent rentals located in G-10 Markaz, Islamabad. Top-rated 5-star services.",
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: "New Lahore Catering & Party Decorators | Event Planner in Islamabad",
  twitterDescription: "Premier event planning, catering food supplies, lighting, party planning, and tent rentals located in G-10 Markaz, Islamabad."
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

const brandStyles = {
  '--brand': '#b91c1c',
  '--brand-dark': '#991b1b',
  '--brand-soft': '#fef2f2',
  '--brand-ink': '#991b1b'
}

const mobileMenuOpen = ref(false)
const todayDayName = ref<string | null>(null)
const expandedReviews = ref<Record<number, boolean>>({})

onMounted(() => {
  try {
    todayDayName.value = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone
    }).format(new Date())
  } catch {
    todayDayName.value = null
  }
})

const cleanAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code
  ].filter(Boolean)
  return parts.length ? parts.join(', ') : business.address.replace(/\|/g, '').trim()
})

const telLink = computed(() => `tel:${business.phone.replace(/[^\+\d]/g, '')}`)
const directionsLink = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`)
const mapEmbedUrl = computed(() => `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`)

const galleryImages = computed(() => {
  const imgs: { url: string; alt: string }[] = []
  if (business.thumbnail) {
    imgs.push({ url: business.thumbnail, alt: `${business.title} – Event Planner` })
  }
  for (const rev of business.user_reviews) {
    if (rev.Images) {
      for (const imgUrl of rev.Images) {
        imgs.push({ url: imgUrl, alt: `Photo shared by ${rev.Name} in a Google review` })
      }
    }
  }
  return imgs
})

const toggleReadMore = (index: number) => {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

const formatDate = (isoStr: string) => {
  try {
    const d = new Date(isoStr)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(d)
  } catch {
    return ''
  }
}
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-white text-stone-900 font-sans selection:bg-(--brand) selection:text-white antialiased">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand)">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-lg sm:text-xl font-bold tracking-tight text-stone-900 truncate max-w-xs sm:max-w-md">
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center space-x-8 text-sm font-medium text-stone-700">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a v-if="galleryImages.length > 0" href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center space-x-3">
          <a
            :href="telLink"
            class="inline-flex items-center justify-center px-4 py-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-xs transition-all motion-reduce:transition-none"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>

        <button
          type="button"
          class="md:hidden p-2 text-stone-700 hover:text-stone-900 rounded-lg focus-visible:ring-2 focus-visible:ring-(--brand)"
          @click="mobileMenuOpen = !mobileMenuOpen"
          aria-label="Toggle menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div
        v-if="mobileMenuOpen"
        id="mobile-menu"
        class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >About</a>
        <a
          href="#services"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >Services</a>
        <a
          v-if="galleryImages.length > 0"
          href="#gallery"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >Gallery</a>
        <a
          href="#reviews"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >Reviews</a>
        <a
          href="#hours"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >Hours</a>
        <a
          href="#contact"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >Contact</a>
        <div class="pt-2">
          <a
            :href="telLink"
            class="flex items-center justify-center w-full px-4 py-3 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-xs"
            @click="mobileMenuOpen = false"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative bg-stone-900 text-white overflow-hidden py-20 lg:py-32">
        <div v-if="business.thumbnail" class="absolute inset-0 z-0 opacity-30 mix-blend-luminosity">
          <img
            :src="business.thumbnail"
            :alt="`${business.title} – Event Planner`"
            class="w-full h-full object-cover"
            width="1200"
            height="630"
            loading="eager"
            fetchpriority="high"
          />
        </div>
        <div class="absolute inset-0 bg-gradient-to-t from-stone-950 via-stone-900/80 to-stone-900/40 z-0"></div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl space-y-6">
            <div class="inline-flex items-center space-x-2 px-3 py-1 rounded-full bg-white/10 backdrop-blur-md text-stone-200 text-xs sm:text-sm font-medium">
              <UIcon name="i-lucide-star" class="w-4 h-4 text-amber-400 fill-amber-400" />
              <span>{{ business.review_rating }}.0 Google Rating · {{ business.review_count }} Verified Reviews</span>
            </div>

            <h1 class="font-serif text-4xl sm:text-6xl lg:text-7xl font-bold tracking-tight text-balance">
              {{ business.title }}
            </h1>

            <p class="text-lg sm:text-xl text-stone-300 font-light text-balance leading-relaxed">
              Your premier {{ business.category.toLowerCase() }} and celebration partner in {{ business.complete_address.borough || business.complete_address.city }}. Providing exquisite catering, custom party decor, lighting, and tent rentals.
            </p>

            <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
              <a
                :href="telLink"
                class="inline-flex items-center justify-center px-8 py-4 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-md transition-all motion-reduce:transition-none"
              >
                <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                Call {{ business.phone }}
              </a>
              <a
                :href="directionsLink"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center justify-center px-8 py-4 text-base font-semibold text-stone-900 bg-white hover:bg-stone-100 rounded-xl shadow-md transition-all motion-reduce:transition-none"
              >
                <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-(--brand)" />
                Get Directions
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-b border-stone-200 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left">
            <div class="flex items-center justify-center md:justify-start space-x-3">
              <div class="p-2.5 rounded-lg bg-white shadow-xs text-(--brand)">
                <UIcon name="i-lucide-star" class="w-6 h-6 fill-amber-400 text-amber-400" />
              </div>
              <div>
                <p class="text-xs text-stone-500 uppercase tracking-wider font-semibold">Rating</p>
                <p class="text-sm font-bold text-stone-900">{{ business.review_rating }} / 5.0 ({{ business.review_count }} reviews)</p>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start space-x-3">
              <div class="p-2.5 rounded-lg bg-white shadow-xs text-(--brand)">
                <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
              </div>
              <div>
                <p class="text-xs text-stone-500 uppercase tracking-wider font-semibold">Location</p>
                <p class="text-sm font-bold text-stone-900">{{ business.complete_address.city }}</p>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start space-x-3">
              <div class="p-2.5 rounded-lg bg-white shadow-xs text-(--brand)">
                <UIcon name="i-lucide-clock" class="w-6 h-6" />
              </div>
              <div>
                <p class="text-xs text-stone-500 uppercase tracking-wider font-semibold">Availability</p>
                <p class="text-sm font-bold text-stone-900">Open 24 Hours Daily</p>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start space-x-3">
              <div class="p-2.5 rounded-lg bg-white shadow-xs text-(--brand)">
                <UIcon name="i-lucide-globe" class="w-6 h-6" />
              </div>
              <div>
                <p class="text-xs text-stone-500 uppercase tracking-wider font-semibold">Specialty</p>
                <p class="text-sm font-bold text-stone-900">Catering & Event Decor</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <div class="inline-flex items-center space-x-2 text-(--brand) font-semibold text-sm uppercase tracking-wider">
                <span>About Our Services</span>
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Crafting Unforgettable Events and Celebrations in Islamabad
              </h2>
              <p class="text-stone-600 leading-relaxed">
                Located in the heart of {{ business.complete_address.borough || business.complete_address.city }}, <span class="font-semibold text-stone-900">{{ business.title }}</span> has earned a stellar reputation for excellence in event planning, professional catering food supplies, party decoration, tent rental services, and specialized lighting solutions.
              </p>
              <p class="text-stone-600 leading-relaxed">
                Backed by 18 five-star reviews from satisfied clients, our professional staff and efficient management ensure that every wedding, mehndi, and private gathering is executed flawlessly with premium taste and stunning presentation.
              </p>

              <div class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start space-x-3">
                  <div class="mt-1 p-1 rounded-full bg-(--brand-soft) text-(--brand)">
                    <UIcon name="i-lucide-star" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">Expert Catering</h3>
                    <p class="text-xs text-stone-500">Authentic Sindhi Biryani, Pulao, & Qorma</p>
                  </div>
                </div>
                <div class="flex items-start space-x-3">
                  <div class="mt-1 p-1 rounded-full bg-(--brand-soft) text-(--brand)">
                    <UIcon name="i-lucide-star" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">Party Decoration</h3>
                    <p class="text-xs text-stone-500">Complete tent rental & lighting setups</p>
                  </div>
                </div>
              </div>
            </div>

            <div v-if="galleryImages.length > 0" class="relative">
              <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-xl border border-stone-100 bg-stone-100">
                <img
                  :src="galleryImages[0].url"
                  :alt="galleryImages[0].alt"
                  class="w-full h-full object-cover"
                  width="800"
                  height="600"
                  loading="lazy"
                />
              </div>
              <div v-if="galleryImages.length > 1" class="absolute -bottom-6 -right-6 hidden sm:block w-48 aspect-4/3 rounded-xl overflow-hidden shadow-lg border-4 border-white bg-stone-100">
                <img
                  :src="galleryImages[1].url"
                  :alt="galleryImages[1].alt"
                  class="w-full h-full object-cover"
                  width="400"
                  height="300"
                  loading="lazy"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings -->
      <section id="services" class="py-20 lg:py-28 bg-stone-50 border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-(--brand) font-semibold text-sm uppercase tracking-wider">What We Offer</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Our Specialties & Expertise
            </h2>
            <p class="text-stone-600">
              Comprehensive event planning and catering solutions tailored to your specific celebration requirements.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="(cat, index) in business.categories"
              :key="index"
              class="bg-white p-8 rounded-2xl shadow-xs border border-stone-200 hover:shadow-md transition-shadow"
            >
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-star" class="w-6 h-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-stone-900 mb-3">{{ cat }}</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Professional {{ cat.toLowerCase() }} services delivered with competent staff, efficient management, and exceptional attention to detail.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length > 0" id="gallery" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-(--brand) font-semibold text-sm uppercase tracking-wider">Visual Showcase</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Photos Shared by Guests on Google
            </h2>
            <p class="text-stone-600">
              A glimpse into our catering setups, mouth-watering dishes, and previous event decorations.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(img, idx) in galleryImages.slice(0, 9)"
              :key="idx"
              class="aspect-4/3 rounded-xl overflow-hidden shadow-xs border border-stone-200 bg-stone-100 group"
            >
              <img
                :src="img.url"
                :alt="img.alt"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300 motion-reduce:transition-none"
                width="600"
                height="450"
                loading="lazy"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-stone-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-amber-400 font-semibold text-sm uppercase tracking-wider">Client Trust</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-balance">
              Why Clients Choose New Lahore Catering
            </h2>
            <p class="text-stone-300">
              Direct insights and experiences from guests and event organizers who have partnered with us over the years.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-stone-800 p-8 rounded-2xl border border-stone-700/50 space-y-4">
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
              </div>
              <blockquote class="text-stone-300 text-sm leading-relaxed italic">
                "Best catering services. I've been using their services and ordering daigs from last 5 to 6 years, their taste is awsome and they always keep customer preferences in mind."
              </blockquote>
              <p class="text-xs font-semibold text-stone-400">— HJ Reviews (Google Review)</p>
            </div>

            <div class="bg-stone-800 p-8 rounded-2xl border border-stone-700/50 space-y-4">
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
              </div>
              <blockquote class="text-stone-300 text-sm leading-relaxed italic">
                "Our Mehndi event was arranged by them last night and everything turned out so good. Their puri channy halwa and the best was qorma. Everything was well managed ✨"
              </blockquote>
              <p class="text-xs font-semibold text-stone-400">— Shanza Arshad (Google Review)</p>
            </div>

            <div class="bg-stone-800 p-8 rounded-2xl border border-stone-700/50 space-y-4">
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
              </div>
              <blockquote class="text-stone-300 text-sm leading-relaxed italic">
                "Professional people with competent staff and efficient management. Reputed name in catering and decoration field."
              </blockquote>
              <p class="text-xs font-semibold text-stone-400">— Jawad Hussain (Google Review)</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-3 gap-12 items-start mb-16">
            <div class="space-y-4">
              <span class="text-(--brand) font-semibold text-sm uppercase tracking-wider">Customer Feedback</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Selected Reviews
              </h2>
              <p class="text-stone-600 text-sm leading-relaxed">
                All {{ business.review_count }} verified Google reviews rate New Lahore Catering & Party Decorators at a perfect 5.0 out of 5 stars.
              </p>
              <div class="pt-2">
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center text-sm font-semibold text-(--brand) hover:underline"
                >
                  Read all reviews on Google
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-2 bg-stone-50 p-8 rounded-2xl border border-stone-200">
              <div class="flex items-center space-x-6 mb-8 pb-8 border-b border-stone-200">
                <div class="text-4xl sm:text-5xl font-serif font-bold text-stone-900">5.0</div>
                <div>
                  <div class="flex text-amber-400 mb-1">
                    <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                  </div>
                  <p class="text-sm text-stone-600">Based on {{ business.review_count }} Google reviews</p>
                </div>
              </div>

              <!-- Rating distribution bars -->
              <div class="space-y-3">
                <div v-for="stars in [5, 4, 3, 2, 1]" :key="stars" class="flex items-center text-sm">
                  <span class="w-12 text-stone-600 font-medium">{{ stars }} star</span>
                  <div class="flex-1 mx-4 h-3 bg-stone-200 rounded-full overflow-hidden">
                    <div
                      class="h-full bg-amber-400 rounded-full"
                      :style="{ width: stars === 5 ? '100%' : '0%' }"
                    ></div>
                  </div>
                  <span class="w-10 text-right text-stone-500 font-medium">
                    {{ business.reviews_per_rating[String(stars)] || 0 }}
                  </span>
                </div>
              </div>
            </div>
          </div>

          <!-- Review cards grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div
              v-for="(rev, idx) in business.user_reviews"
              :key="idx"
              class="bg-white p-6 rounded-2xl border border-stone-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center space-x-3">
                    <img
                      :src="rev.ProfilePicture"
                      :alt="rev.Name"
                      class="w-10 h-10 rounded-full object-cover bg-stone-100"
                      width="40"
                      height="40"
                      loading="lazy"
                    />
                    <div>
                      <h3 class="font-semibold text-stone-900 text-sm">{{ rev.Name }}</h3>
                      <p class="text-xs text-stone-500">{{ formatDate(rev.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="n in rev.Rating" :key="n" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                  </div>
                </div>

                <p
                  class="text-stone-700 text-sm whitespace-pre-line leading-relaxed"
                  :class="{ 'line-clamp-3': !expandedReviews[idx] }"
                >
                  {{ rev.Description }}
                </p>
              </div>

              <div v-if="rev.Description && rev.Description.length > 150">
                <button
                  type="button"
                  class="text-xs font-semibold text-(--brand) hover:underline focus:outline-hidden"
                  @click="toggleReadMore(idx)"
                >
                  {{ expandedReviews[idx] ? 'Show less' : 'Read more' }}
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-(--brand) font-semibold text-sm uppercase tracking-wider">Schedule</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Opening Hours
            </h2>
            <p class="text-stone-600">
              We are available around the clock to serve your event and catering needs.
            </p>
          </div>

          <div class="bg-white rounded-2xl shadow-xs border border-stone-200 overflow-hidden">
            <div
              v-for="(hoursList, dayName) in business.open_hours"
              :key="dayName"
              class="flex items-center justify-between px-6 py-4 border-b border-stone-100 last:border-b-0 text-sm"
              :class="{ 'bg-(--brand-soft)/50 font-semibold text-(--brand)': todayDayName === dayName }"
            >
              <div class="flex items-center space-x-2">
                <span class="text-stone-900">{{ dayName }}</span>
                <span v-if="todayDayName === dayName" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-medium">Today</span>
              </div>
              <span class="text-stone-600 font-medium">
                {{ Array.isArray(hoursList) ? hoursList.join(', ') : hoursList }}
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <span class="text-(--brand) font-semibold text-sm uppercase tracking-wider">Location & Contact</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Visit Our Office or Call Us
              </h2>
              <p class="text-stone-600 leading-relaxed">
                Stop by our shop in Islamabad to discuss your upcoming event menus, lighting requirements, and party decor options in person.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start space-x-4">
                  <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand)">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Address</h3>
                    <p class="text-stone-600 text-sm mt-0.5">{{ cleanAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start space-x-4">
                  <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand)">
                    <UIcon name="i-lucide-phone" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Phone</h3>
                    <a :href="telLink" class="text-stone-600 text-sm mt-0.5 hover:text-(--brand) transition-colors block">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-4 flex flex-wrap gap-4">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center px-6 py-3 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-all"
                >
                  <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
                  Call Now
                </a>
                <a
                  :href="directionsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3 text-sm font-semibold text-stone-900 bg-stone-100 hover:bg-stone-200 rounded-xl transition-all"
                >
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 mr-2 text-(--brand)" />
                  Get Directions
                </a>
              </div>
            </div>

            <!-- Map -->
            <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-md border border-stone-200 bg-stone-100">
              <iframe
                :src="mapEmbedUrl"
                class="w-full h-full border-0"
                allowfullscreen
                loading="lazy"
                :title="`Map showing ${business.title}`"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 pb-12 border-b border-stone-800">
          <div class="md:col-span-2 space-y-4">
            <h3 class="font-serif text-xl font-bold text-white">{{ business.title }}</h3>
            <p class="text-sm text-stone-400 max-w-sm leading-relaxed">
              Your trusted event planner, catering food supplier, lighting store, party planner, and tent rental service in Islamabad, Pakistan.
            </p>
            <div class="flex items-center space-x-2 text-stone-300 text-sm">
              <UIcon name="i-lucide-star" class="w-4 h-4 text-amber-400 fill-amber-400" />
              <span>5.0 Star Rating (18 Google Reviews)</span>
            </div>
          </div>

          <div class="space-y-4">
            <h4 class="font-semibold text-white text-sm">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li v-if="galleryImages.length > 0"><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="font-semibold text-white text-sm">Contact & Location</h4>
            <p class="text-sm leading-relaxed">{{ cleanAddress }}</p>
            <p class="text-sm"><a :href="telLink" class="hover:text-white transition-colors">{{ business.phone }}</a></p>
            <div>
              <a
                :href="business.link"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center text-xs font-semibold text-stone-300 hover:text-white"
              >
                View on Google Maps
                <UIcon name="i-lucide-arrow-right" class="w-3.5 h-3.5 ml-1" />
              </a>
            </div>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p class="mt-4 sm:mt-0">Powered by verified business data.</p>
        </div>
      </div>
    </footer>
  </div>
</template>
