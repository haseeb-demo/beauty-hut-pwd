<script setup lang="ts">
import { ref, computed } from 'vue'

const business = {
  title: "Beauty Hut Pwd",
  category: "Beauty salon",
  categories: [
    "Beauty salon", "Day spa", "Eyelash salon", "Laser hair removal service",
    "Make-up artist", "Nail salon", "Skin care clinic", "Spa", "Hairdresser", "Waxing hair removal service"
  ],
  address: "B, house no 45، lane 1, main Main PWD Rd, behind KFC, Block B PWD Society, Islamabad, Pakistan",
  phone: "+92 346 8560773",
  review_count: 591,
  review_rating: 4.5,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeUOeSyVQKGej6nkGhgQx8yj-jiFJJqm9CG2OyVAq_osJibsZbv6Mgdc61xbrpg5qIX4MheRO0sA2lYfFlQbs5iS4aWCYLE2Usa6Smn8d8WN0AIx_NGPR64Pp1hsyvnRQBa6paDrA=w408-h544-k-no",
  open_hours: {
    "Monday": ["10 AM–9 PM"],
    "Tuesday": ["10 AM–9 PM"],
    "Wednesday": ["10 AM–9 PM"],
    "Thursday": ["10 AM–9 PM"],
    "Friday": ["10 AM–9 PM"],
    "Saturday": ["10 AM–9 PM"],
    "Sunday": ["10 AM–9 PM"]
  },
  user_reviews: [
    {
      Name: "Aiman Shah",
      Rating: 4,
      Description: "Got my wax haircut and blow dry from Saima. She was absolutely amazing and gentle to my Skin and Hair, she listened and understood what I wanted. I absolutely loved her services.",
      When: "a month ago"
    },
    {
      Name: "Zara Fatima",
      Rating: 5,
      Description: "I had a wonderful experience! Madiha did an amazing job with my facial, leaving my skin feeling fresh, clean, and glowing. Muneeba and Radika were also excellent with the manicure and pedicure.",
      When: "3 weeks ago"
    },
    {
      Name: "Nayyab Farooq Satti",
      Rating: 5,
      Description: "I am a regular client of thid beauty aesthetic space. Its a best place to get relax and get tour services done mainly i go for Mani pedi and massage.",
      When: "3 months ago"
    },
    {
      Name: "Muskan Sarfaraz",
      Rating: 5,
      Description: "OMG!!!!!I love these Gel Nails (tips) ... madiha have done my nails from pwd branch.. she is so polite and good at her work.",
      When: "2 weeks ago"
    },
    {
      Name: "Shamoona Wajid",
      Rating: 4,
      Description: "Absolutely loved my makeup! ❤️ Asma did an amazing job, creating such a beautiful and flawless look. The makeup was perfectly blended, elegant, and exactly what I wanted.",
      When: "a month ago"
    }
  ],
  map_link: "https://www.google.com/maps/place/Beauty+Hut+Pwd/data=!4m7!3m6!1s0x38dfedc8733ea95b:0xcef3444060e70e71!8m2!3d33.570561!4d73.1422249!16s%2Fg%2F11gm9nbwj4!19sChIJW6k-c8jt3zgRcQ7nYEBE884?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1"
}

// SEO Meta
useSeoMeta({
  title: `${business.title} | Premium ${business.category} in Islamabad`,
  description: `Experience luxury beauty treatments at ${business.title}. Specializing in ${business.categories.slice(0, 5).join(', ')}. Over 590 happy clients with a 4.5-star rating.`,
  ogTitle: business.title,
  ogDescription: `Visit ${business.title} for professional hair, nail, and skin care services in Islamabad.`,
  ogImage: business.thumbnail,
  twitterCard: 'summary_large_image',
})

// MANDATORY: Never remove or modify this call.
defineOgImage('BusinessInfo.takumi', {}, {
  key: 'og',
  width: 1200,
  height: 630
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800
})

const isMenuOpen = ref(false)

const services = [
  { name: 'Hairdressing', icon: 'i-lucide-scissors', desc: 'Expert haircuts, styling, and professional blow dry services tailored to your look.' },
  { name: 'Skin Care', icon: 'i-lucide-sparkles', desc: 'Revitalizing facials and clinical skin treatments for a fresh, glowing complexion.' },
  { name: 'Nail Salon', icon: 'i-lucide-hand', desc: 'Premium gel nails, manicures, and pedicures with meticulous attention to detail.' },
  { name: 'Make-up Artist', icon: 'i-lucide-palette', desc: 'Flawless makeup for weddings, parties, and special occasions by expert artists.' },
  { name: 'Laser & Waxing', icon: 'i-lucide-zap', desc: 'Smooth, long-lasting hair removal services using advanced and gentle techniques.' },
  { name: 'Spa & Massage', icon: 'i-lucide-flower-2', desc: 'Relaxing body massages and day spa treatments to rejuvenate your mind and body.' }
]

const currentDay = computed(() => {
  return new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
})

const scrollTo = (id: string) => {
  const el = document.getElementById(id)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
    isMenuOpen.ref = false
  }
}
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-gray-900 selection:bg-pink-100 selection:text-pink-900">
    <!-- Header -->
    <header class="fixed top-0 z-50 w-full border-b border-gray-100 bg-white/80 backdrop-blur-md">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <div class="flex h-10 w-10 items-center justify-center rounded-full bg-pink-600 text-white">
            <UIcon name="i-lucide-heart" class="h-6 w-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-gray-900">Beauty Hut</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex md:items-center md:gap-8">
          <button @click="scrollTo('home')" class="text-sm font-medium text-gray-600 transition-colors hover:text-pink-600">Home</button>
          <button @click="scrollTo('about')" class="text-sm font-medium text-gray-600 transition-colors hover:text-pink-600">About</button>
          <button @click="scrollTo('services')" class="text-sm font-medium text-gray-600 transition-colors hover:text-pink-600">Services</button>
          <button @click="scrollTo('reviews')" class="text-sm font-medium text-gray-600 transition-colors hover:text-pink-600">Reviews</button>
          <button @click="scrollTo('contact')" class="text-sm font-medium text-gray-600 transition-colors hover:text-pink-600">Contact</button>
          <UButton
            color="pink"
            variant="solid"
            size="lg"
            :to="`tel:${business.phone}`"
            class="rounded-full px-6 font-semibold shadow-sm transition-transform active:scale-95"
          >
            Call to Book
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <div class="md:hidden">
          <UButton
            color="gray"
            variant="ghost"
            icon="i-lucide-menu"
            @click="isMenuOpen = !isMenuOpen"
          />
        </div>
      </div>

      <!-- Mobile Nav -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="translate-y-[-10px] opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="translate-y-[-10px] opacity-0"
      >
        <div v-if="isMenuOpen" class="border-t border-gray-100 bg-white p-4 shadow-xl md:hidden">
          <div class="flex flex-col gap-4">
            <button @click="scrollTo('home')" class="text-left text-lg font-medium">Home</button>
            <button @click="scrollTo('about')" class="text-left text-lg font-medium">About</button>
            <button @click="scrollTo('services')" class="text-left text-lg font-medium">Services</button>
            <button @click="scrollTo('reviews')" class="text-left text-lg font-medium">Reviews</button>
            <button @click="scrollTo('contact')" class="text-left text-lg font-medium">Contact</button>
            <UButton block color="pink" size="xl" :to="`tel:${business.phone}`">Call Now</UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main class="pt-20">
      <!-- Hero Section -->
      <section id="home" class="relative overflow-hidden bg-gray-50/50 py-16 sm:py-24 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-2">
            <div class="relative z-10 text-center lg:text-left">
              <UBadge
                color="pink"
                variant="subtle"
                class="mb-4 rounded-full px-4 py-1 text-xs font-bold tracking-widest uppercase"
              >
                {{ business.category }}
              </UBadge>
              <h1 class="mb-6 text-4xl font-extrabold tracking-tight text-gray-900 sm:text-6xl lg:text-7xl">
                Redefine Your <span class="text-pink-600">Beauty</span>
              </h1>
              <p class="mx-auto mb-8 max-w-lg text-lg leading-relaxed text-gray-600 lg:mx-0">
                Islamabad's premier aesthetic space. We offer professional hair, skin, and nail treatments designed to make you feel confident and radiant.
              </p>
              <div class="flex flex-col items-center justify-center gap-4 sm:flex-row lg:justify-start">
                <UButton
                  size="xl"
                  color="pink"
                  class="w-full rounded-full px-8 shadow-lg transition-all hover:shadow-pink-200 sm:w-auto"
                  :to="`tel:${business.phone}`"
                >
                  Book Appointment
                </UButton>
                <UButton
                  size="xl"
                  color="gray"
                  variant="ghost"
                  class="w-full rounded-full px-8 sm:w-auto"
                  @click="scrollTo('services')"
                >
                  Explore Services
                </UButton>
              </div>
              <div class="mt-8 flex items-center justify-center gap-4 lg:justify-start">
                <div class="flex -space-x-2">
                  <UAvatar v-for="i in 4" :key="i" src="https://i.pravatar.cc/100" size="sm" class="ring-2 ring-white" />
                </div>
                <div class="text-sm font-medium text-gray-600">
                  <span class="font-bold text-gray-900">{{ business.review_rating }} / 5</span> from {{ business.review_count }}+ reviews
                </div>
              </div>
            </div>
            <div class="relative flex justify-center">
              <div class="relative h-[400px] w-full max-w-[500px] overflow-hidden rounded-3xl shadow-2xl lg:h-[600px]">
                <img
                  :src="business.thumbnail"
                  :alt="business.title"
                  class="h-full w-full object-cover transition-transform duration-700 hover:scale-105"
                  loading="eager"
                />
                <div class="absolute inset-0 bg-linear-to-t from-black/20 to-transparent"></div>
              </div>
              <!-- Decorative elements -->
              <div class="absolute -top-6 -right-6 -z-10 h-32 w-32 rounded-full bg-pink-100 blur-3xl"></div>
              <div class="absolute -bottom-10 -left-10 -z-10 h-64 w-64 rounded-full bg-pink-50 blur-3xl"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats Bar -->
      <section class="border-y border-gray-100 bg-white py-8">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-wrap items-center justify-center gap-8 md:justify-between">
            <div class="text-center md:text-left">
              <p class="text-3xl font-bold text-gray-900">4.5★</p>
              <p class="text-sm font-medium text-gray-500 uppercase">Google Rating</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-3xl font-bold text-gray-900">590+</p>
              <p class="text-sm font-medium text-gray-500 uppercase">Happy Clients</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-3xl font-bold text-gray-900">10+</p>
              <p class="text-sm font-medium text-gray-500 uppercase">Years Excellence</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-3xl font-bold text-gray-900">Open</p>
              <p class="text-sm font-medium text-gray-500 uppercase">Daily 10AM - 9PM</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-16 lg:grid-cols-2">
            <div class="order-2 lg:order-1">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4 pt-12">
                  <img src="https://images.unsplash.com/photo-1560750588-73207b1ef5b8?auto=format&fit=crop&q=80&w=400" alt="Spa ambiance" class="rounded-2xl shadow-lg" />
                  <img src="https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?auto=format&fit=crop&q=80&w=400" alt="Cosmetics" class="rounded-2xl shadow-lg" />
                </div>
                <div class="space-y-4">
                  <img src="https://images.unsplash.com/photo-1616394584738-fc6e612e71b9?auto=format&fit=crop&q=80&w=400" alt="Skincare" class="rounded-2xl shadow-lg" />
                  <img src="https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&q=80&w=400" alt="Massage" class="rounded-2xl shadow-lg" />
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="mb-6 text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">About Beauty Hut</h2>
              <p class="mb-6 text-lg leading-relaxed text-gray-600">
                Beauty Hut PWD is more than just a salon; it's a sanctuary where aesthetic expertise meets a relaxing atmosphere. Located in the heart of Block B, PWD Society, we have established ourselves as Islamabad's go-to destination for high-end beauty and wellness services.
              </p>
              <p class="mb-8 text-lg leading-relaxed text-gray-600">
                Our team of dedicated professionals, including specialists like Saima, Madiha, and Muneeba, are committed to providing personalized care that listens to your needs and exceeds your expectations.
              </p>
              <ul class="mb-10 grid grid-cols-1 gap-4 sm:grid-cols-2">
                <li class="flex items-center gap-3 text-gray-700">
                  <UIcon name="i-lucide-check-circle" class="h-5 w-5 text-pink-600" />
                  <span>Certified Professionals</span>
                </li>
                <li class="flex items-center gap-3 text-gray-700">
                  <UIcon name="i-lucide-check-circle" class="h-5 w-5 text-pink-600" />
                  <span>Premium Products</span>
                </li>
                <li class="flex items-center gap-3 text-gray-700">
                  <UIcon name="i-lucide-check-circle" class="h-5 w-5 text-pink-600" />
                  <span>Hygienic Environment</span>
                </li>
                <li class="flex items-center gap-3 text-gray-700">
                  <UIcon name="i-lucide-check-circle" class="h-5 w-5 text-pink-600" />
                  <span>Wheelchair Accessible</span>
                </li>
              </ul>
              <UButton
                color="pink"
                variant="outline"
                size="lg"
                class="rounded-full px-8"
                @click="scrollTo('contact')"
              >
                Visit Us Today
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="bg-gray-50 py-20 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="mb-4 text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Our Signature Services</h2>
          <p class="mx-auto mb-16 max-w-2xl text-lg text-gray-600">
            From hair transformations to clinical skin treatments, explore our range of expert beauty services.
          </p>
          <div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <UCard
              v-for="service in services"
              :key="service.name"
              class="group transform border-none bg-white transition-all duration-300 hover:-translate-y-2 hover:shadow-xl"
              :ui="{ body: { padding: 'p-8' } }"
            >
              <div class="mb-6 inline-flex h-16 w-16 items-center justify-center rounded-2xl bg-pink-50 text-pink-600 transition-colors group-hover:bg-pink-600 group-hover:text-white">
                <UIcon :name="service.icon" class="h-8 w-8" />
              </div>
              <h3 class="mb-3 text-xl font-bold text-gray-900">{{ service.name }}</h3>
              <p class="text-gray-600">{{ service.desc }}</p>
            </UCard>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-16 flex flex-col items-center justify-between gap-4 md:flex-row md:items-end">
            <div class="text-center md:text-left">
              <h2 class="mb-2 text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">What Our Clients Say</h2>
              <p class="text-lg text-gray-600">Real feedback from our regular clients.</p>
            </div>
            <div class="flex items-center gap-2 rounded-xl bg-pink-50 px-6 py-3">
              <div class="flex text-pink-600">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="h-5 w-5 fill-current" />
              </div>
              <span class="font-bold text-pink-900">{{ business.review_rating }} / 5.0</span>
            </div>
          </div>

          <div class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
            <UCard
              v-for="review in business.user_reviews"
              :key="review.Name"
              class="border-gray-100 shadow-sm"
              :ui="{ body: { padding: 'p-6' } }"
            >
              <div class="mb-4 flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="flex h-10 w-10 items-center justify-center rounded-full bg-gray-100 font-bold text-pink-600 uppercase">
                    {{ review.Name.charAt(0) }}
                  </div>
                  <div>
                    <h4 class="text-sm font-bold text-gray-900">{{ review.Name }}</h4>
                    <p class="text-xs text-gray-500">{{ review.When }}</p>
                  </div>
                </div>
                <div class="flex text-pink-600">
                  <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="h-4 w-4 fill-current" />
                </div>
              </div>
              <p class="text-sm italic leading-relaxed text-gray-600">"{{ review.Description }}"</p>
            </UCard>
          </div>
        </div>
      </section>

      <!-- Contact & Hours Section -->
      <section id="contact" class="bg-gray-900 py-20 text-white sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="mb-8 text-3xl font-bold tracking-tight sm:text-4xl">Visit Our Space</h2>
              <div class="space-y-8">
                <div class="flex items-start gap-4">
                  <div class="mt-1 flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-white/10">
                    <UIcon name="i-lucide-map-pin" class="h-5 w-5 text-pink-500" />
                  </div>
                  <div>
                    <h4 class="mb-1 font-bold">Address</h4>
                    <p class="text-gray-400">{{ business.address }}</p>
                    <UButton
                      variant="link"
                      color="pink"
                      :to="business.map_link"
                      target="_blank"
                      class="mt-2 p-0 font-semibold"
                    >
                      Get Directions
                    </UButton>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="mt-1 flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-white/10">
                    <UIcon name="i-lucide-phone" class="h-5 w-5 text-pink-500" />
                  </div>
                  <div>
                    <h4 class="mb-1 font-bold">Phone</h4>
                    <p class="text-gray-400">Call us to schedule your visit</p>
                    <a :href="`tel:${business.phone}`" class="text-xl font-bold text-white transition-colors hover:text-pink-400">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="mt-1 flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-white/10">
                    <UIcon name="i-lucide-clock" class="h-5 w-5 text-pink-500" />
                  </div>
                  <div class="w-full">
                    <h4 class="mb-1 font-bold">Opening Hours</h4>
                    <div class="grid grid-cols-2 gap-x-8 gap-y-2 text-sm">
                      <div
                        v-for="(hours, day) in business.open_hours"
                        :key="day"
                        :class="['flex justify-between py-1 border-b border-white/5', day === currentDay ? 'text-pink-400 font-bold' : 'text-gray-400']"
                      >
                        <span>{{ day }}</span>
                        <span>{{ hours[0] }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
            <div class="relative min-h-[400px] overflow-hidden rounded-3xl bg-gray-800">
              <!-- Placeholder for Map Embed -->
              <div class="absolute inset-0 flex flex-col items-center justify-center bg-gray-800 p-8 text-center">
                <UIcon name="i-lucide-map" class="mb-4 h-16 w-16 text-gray-700" />
                <h3 class="mb-4 text-xl font-bold">Find us in PWD Islamabad</h3>
                <p class="mb-8 text-gray-400">We are located behind KFC on the Main PWD Road.</p>
                <UButton
                  color="white"
                  variant="solid"
                  size="xl"
                  class="rounded-full"
                  :to="business.map_link"
                  target="_blank"
                >
                  Open in Google Maps
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-gray-100 bg-white py-12">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 md:grid-cols-4">
          <div class="md:col-span-1">
            <div class="mb-6 flex items-center gap-2">
              <div class="flex h-8 w-8 items-center justify-center rounded-full bg-pink-600 text-white">
                <UIcon name="i-lucide-heart" class="h-5 w-5" />
              </div>
              <span class="text-xl font-bold tracking-tight text-gray-900">Beauty Hut</span>
            </div>
            <p class="text-sm leading-relaxed text-gray-500">
              Premium beauty and aesthetic services in Islamabad. Experience relaxation and professional care.
            </p>
          </div>
          <div>
            <h4 class="mb-4 text-sm font-bold text-gray-900 uppercase tracking-wider">Navigation</h4>
            <ul class="space-y-2 text-sm text-gray-500">
              <li><button @click="scrollTo('home')" class="hover:text-pink-600">Home</button></li>
              <li><button @click="scrollTo('about')" class="hover:text-pink-600">About</button></li>
              <li><button @click="scrollTo('services')" class="hover:text-pink-600">Services</button></li>
              <li><button @click="scrollTo('reviews')" class="hover:text-pink-600">Reviews</button></li>
            </ul>
          </div>
          <div>
            <h4 class="mb-4 text-sm font-bold text-gray-900 uppercase tracking-wider">Contact</h4>
            <ul class="space-y-2 text-sm text-gray-500">
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="h-4 w-4" />
                {{ business.phone }}
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="h-4 w-4 shrink-0" />
                <span>Block B PWD Society, Islamabad</span>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="mb-4 text-sm font-bold text-gray-900 uppercase tracking-wider">Newsletter</h4>
            <p class="mb-4 text-xs text-gray-500">Join for beauty tips and exclusive offers.</p>
            <div class="flex gap-2">
              <input type="email" placeholder="Email" class="w-full rounded-lg border border-gray-200 bg-gray-50 px-3 py-2 text-sm focus:border-pink-500 focus:outline-hidden" />
              <UButton color="pink" icon="i-lucide-send" />
            </div>
          </div>
        </div>
        <div class="mt-12 border-t border-gray-100 pt-8 text-center text-sm text-gray-400">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Fixed Floating Action -->
    <div class="fixed bottom-6 right-6 z-40 md:hidden">
      <UButton
        color="pink"
        size="xl"
        icon="i-lucide-phone"
        class="h-14 w-14 rounded-full shadow-2xl"
        :to="`tel:${business.phone}`"
      />
    </div>
  </div>
</template>

<style>
@keyframes fade-in {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-fade-in {
  animation: fade-in 0.6s ease-out forwards;
}

html {
  scroll-behavior: smooth;
}

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
</style>
