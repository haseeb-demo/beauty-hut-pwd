<script setup lang="ts">
import { ref, computed } from 'vue'

const business = {
  title: 'Beauty Hut Pwd',
  category: 'Beauty salon',
  categories: [
    'Beauty salon',
    'Day spa',
    'Eyelash salon',
    'Laser hair removal service',
    'Make-up artist',
    'Nail salon',
    'Skin care clinic',
    'Spa',
    'Hairdresser',
    'Waxing hair removal service'
  ],
  address: 'B, house no 45, lane 1, main Main PWD Rd, behind KFC, Block B PWD Society, Islamabad, Pakistan',
  complete_address: {
    borough: 'PWD Housing Society Block B PWD Society',
    street: 'B, house no 45, lane 1, main Main PWD Rd, behind KFC',
    city: 'Islamabad',
    country: 'PK'
  },
  phone: '+92 346 8560773',
  review_count: 591,
  review_rating: 4.5,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLeUOeSyVQKGej6nkGhgQx8yj-jiFJJqm9CG2OyVAq_osJibsZbv6Mgdc61xbrpg5qIX4MheRO0sA2lYfFlQbs5iS4aWCYLE2Usa6Smn8d8WN0AIx_NGPR64Pp1hsyvnRQBa6paDrA=w408-h544-k-no',
  open_hours: {
    Monday: ['10 AM–9 PM'],
    Tuesday: ['10 AM–9 PM'],
    Wednesday: ['10 AM–9 PM'],
    Thursday: ['10 AM–9 PM'],
    Friday: ['10 AM–9 PM'],
    Saturday: ['10 AM–9 PM'],
    Sunday: ['10 AM–9 PM']
  },
  user_reviews: [
    {
      Name: 'Aiman Shah',
      Rating: 4,
      Description: 'Got my wax haircut and blow dry from Saima. She was absolutely amazing and gentle to my Skin and Hair, she listened and understood what I wanted. I absolutely loved her services.',
      When: 'a month ago'
    },
    {
      Name: 'Zara Fatima',
      Rating: 5,
      Description: 'I had a wonderful experience! Madiha did an amazing job with my facial, leaving my skin feeling fresh, clean, and glowing. Muneeba and Radika were also excellent with the manicure and pedicure.',
      When: '3 weeks ago'
    },
    {
      Name: 'Nayyab Farooq Satti',
      Rating: 5,
      Description: 'I am a regular client of this beauty aesthetic space. Its a best place to get relax and get tour services done mainly i go for Mani pedi and massage.',
      When: '3 months ago'
    },
    {
      Name: 'Muskan Sarfaraz',
      Rating: 5,
      Description: 'OMG!!!!!I love these Gel Nails (tips) ... madiha have done my nails from pwd branch.. she is so polite and good at her work.',
      When: '2 weeks ago'
    }
  ],
  about: [
    {
      name: 'Accessibility',
      options: [{ name: 'Wheelchair accessible seating', enabled: true }]
    }
  ]
}

const mobileMenuOpen = ref(false)

const servicesList = [
  { name: 'Hairdressing & Styling', desc: 'Expert cuts, blow dries, and styling tailored to your unique look.', icon: 'i-lucide-scissors' },
  { name: 'Facial & Skin Care', desc: 'Rejuvenating skin treatments for fresh, glowing, and healthy skin.', icon: 'i-lucide-sparkles' },
  { name: 'Manicure & Pedicure', desc: 'Professional nail care, gel tips, and relaxing hand and foot treatments.', icon: 'i-lucide-hand-metal' },
  { name: 'Make-up Artistry', desc: 'Flawless makeup application for events, parties, and special occasions.', icon: 'i-lucide-palette' },
  { name: 'Waxing & Hair Removal', desc: 'Gentle, skin-friendly waxing services for smooth, lasting results.', icon: 'i-lucide-shield-check' },
  { name: 'Day Spa & Massage', desc: 'Unwind and relax with soothing therapeutic massage and spa packages.', icon: 'i-lucide-flower-2' }
]

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: 'Experience premium beauty treatments, hair styling, facials, manicures, and day spa services at Beauty Hut Pwd in Islamabad. Rated 4.5/5 by over 500 clients.',
  ogTitle: `${business.title} | Beauty Salon & Day Spa`,
  ogDescription: 'Professional beauty salon and day spa in PWD Society, Islamabad. Book your appointment today.'
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-pink-100 selection:text-pink-900">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-full bg-pink-50 flex items-center justify-center text-pink-600 font-bold text-lg">
            BH
          </div>
          <div>
            <span class="text-xl font-bold tracking-tight text-gray-900 block leading-tight">{{ business.title }}</span>
            <span class="text-xs text-gray-500 font-medium uppercase tracking-wider">{{ business.category }}</span>
          </div>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
          <a href="#services" class="hover:text-pink-600 transition-colors">Services</a>
          <a href="#about" class="hover:text-pink-600 transition-colors">About</a>
          <a href="#reviews" class="hover:text-pink-600 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-pink-600 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-pink-600 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <UButton
            :to="`tel:${business.phone}`"
            icon="i-lucide-phone"
            color="neutral"
            variant="outline"
            size="md"
            class="rounded-full"
          >
            {{ business.phone }}
          </UButton>
          <UButton
            to="#contact"
            color="primary"
            size="md"
            class="rounded-full bg-pink-600 hover:bg-pink-700 text-white px-5"
          >
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <button
          class="md:hidden p-2 text-gray-600 hover:text-gray-900"
          @click="mobileMenuOpen = !mobileMenuOpen"
          aria-label="Toggle menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" class="md:hidden bg-white border-b border-gray-100 px-4 pt-2 pb-6 space-y-3">
        <a
          href="#services"
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-gray-700 hover:text-pink-600"
        >Services</a>
        <a
          href="#about"
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-gray-700 hover:text-pink-600"
        >About</a>
        <a
          href="#reviews"
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-gray-700 hover:text-pink-600"
        >Reviews</a>
        <a
          href="#hours"
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-gray-700 hover:text-pink-600"
        >Hours</a>
        <a
          href="#contact"
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-gray-700 hover:text-pink-600"
        >Contact</a>
        <div class="pt-4 flex flex-col gap-3">
          <UButton
            :to="`tel:${business.phone}`"
            icon="i-lucide-phone"
            color="neutral"
            variant="outline"
            block
            class="rounded-full"
          >
            Call Now
          </UButton>
          <UButton
            to="#contact"
            block
            class="rounded-full bg-pink-600 hover:bg-pink-700 text-white"
            @click="mobileMenuOpen = false"
          >
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <!-- Hero Section -->
    <section class="relative overflow-hidden bg-gradient-to-b from-pink-50/50 to-white py-20 lg:py-32">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          <div class="lg:col-span-7 space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-pink-100/80 text-pink-700 text-xs font-semibold tracking-wide uppercase">
              <UIcon name="i-lucide-sparkles" class="w-3.5 h-3.5" />
              Premier Beauty Sanctuary in Islamabad
            </div>
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-gray-900 tracking-tight leading-tight">
              Elevate Your Natural Beauty at <span class="text-pink-600">Beauty Hut Pwd</span>
            </h1>
            <p class="text-lg text-gray-600 max-w-2xl leading-relaxed">
              Step into a world of relaxation and rejuvenation. From expert hair styling and flawless makeup to refreshing facials, manicures, and soothing day spa treatments, our professionals are dedicated to your radiance.
            </p>
            <div class="flex flex-wrap items-center gap-4 pt-2">
              <UButton
                to="#contact"
                size="xl"
                class="rounded-full bg-pink-600 hover:bg-pink-700 text-white px-8 font-medium shadow-lg shadow-pink-600/20"
              >
                Book Your Visit
              </UButton>
              <UButton
                to="#services"
                size="xl"
                variant="outline"
                color="neutral"
                class="rounded-full px-8 font-medium border-gray-300 hover:bg-gray-50"
              >
                Explore Services
              </UButton>
            </div>
            <div class="pt-6 border-t border-gray-200/60 flex items-center gap-6">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-current" />
                <span class="font-bold text-gray-900 ml-1 text-lg">{{ business.review_rating }}</span>
              </div>
              <div class="text-sm text-gray-500">
                <span class="font-semibold text-gray-900">{{ business.review_count }}+</span> Verified Client Reviews on Google
              </div>
            </div>
          </div>
          <div class="lg:col-span-5 relative">
            <div class="relative mx-auto max-w-md lg:max-w-none">
              <div class="absolute -inset-4 bg-gradient-to-tr from-pink-200 to-rose-100 rounded-3xl transform rotate-3 filter blur-sm opacity-70"></div>
              <div class="relative rounded-2xl overflow-hidden shadow-2xl bg-white border border-gray-100 aspect-[4/5]">
                <img
                  :src="business.thumbnail"
                  alt="Beauty Hut Pwd salon interior and treatments"
                  class="w-full h-full object-cover"
                  loading="eager"
                />
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Trust / Highlights Section -->
    <section class="py-12 bg-gray-50 border-y border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
          <div class="p-6 bg-white rounded-2xl shadow-sm border border-gray-100">
            <div class="w-12 h-12 mx-auto mb-3 rounded-full bg-pink-50 text-pink-600 flex items-center justify-center">
              <UIcon name="i-lucide-star" class="w-6 h-6 fill-current" />
            </div>
            <div class="text-2xl font-bold text-gray-900">{{ business.review_rating }} / 5.0</div>
            <div class="text-xs text-gray-500 mt-1 uppercase tracking-wider font-medium">Google Rating</div>
          </div>
          <div class="p-6 bg-white rounded-2xl shadow-sm border border-gray-100">
            <div class="w-12 h-12 mx-auto mb-3 rounded-full bg-pink-50 text-pink-600 flex items-center justify-center">
              <UIcon name="i-lucide-users" class="w-6 h-6" />
            </div>
            <div class="text-2xl font-bold text-gray-900">{{ business.review_count }}+</div>
            <div class="text-xs text-gray-500 mt-1 uppercase tracking-wider font-medium">Happy Clients</div>
          </div>
          <div class="p-6 bg-white rounded-2xl shadow-sm border border-gray-100">
            <div class="w-12 h-12 mx-auto mb-3 rounded-full bg-pink-50 text-pink-600 flex items-center justify-center">
              <UIcon name="i-lucide-clock" class="w-6 h-6" />
            </div>
            <div class="text-2xl font-bold text-gray-900">Open Daily</div>
            <div class="text-xs text-gray-500 mt-1 uppercase tracking-wider font-medium">10 AM – 9 PM</div>
          </div>
          <div class="p-6 bg-white rounded-2xl shadow-sm border border-gray-100">
            <div class="w-12 h-12 mx-auto mb-3 rounded-full bg-pink-50 text-pink-600 flex items-center justify-center">
              <UIcon name="i-lucide-accessibility" class="w-6 h-6" />
            </div>
            <div class="text-2xl font-bold text-gray-900">Accessible</div>
            <div class="text-xs text-gray-500 mt-1 uppercase tracking-wider font-medium">Wheelchair Seating</div>
          </div>
        </div>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-24 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          <div class="lg:col-span-6">
            <div class="rounded-2xl overflow-hidden shadow-xl border border-gray-100 bg-gray-50 aspect-[4/3]">
              <img
                :src="business.thumbnail"
                alt="Beauty Hut Pwd Islamabad"
                class="w-full h-full object-cover"
                loading="lazy"
              />
            </div>
          </div>
          <div class="lg:col-span-6 space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-pink-100/80 text-pink-700 text-xs font-semibold tracking-wide uppercase">
              About Our Salon
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
              Your Destination for Ultimate Glamour & Wellness in Islamabad
            </h2>
            <p class="text-gray-600 leading-relaxed">
              Located in Block B PWD Society, Islamabad, Beauty Hut Pwd is a premier aesthetic space dedicated to helping you look and feel your absolute best. Whether you are preparing for a special occasion or seeking routine pampering, our expert stylists and therapists deliver top-tier treatments in a welcoming, serene environment.
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
              <div class="flex items-start gap-3">
                <div class="w-6 h-6 rounded-full bg-pink-100 text-pink-600 flex items-center justify-center flex-shrink-0 mt-0.5">
                  <UIcon name="i-lucide-check" class="w-4 h-4" />
                </div>
                <span class="text-sm font-medium text-gray-700">Experienced & Friendly Professionals</span>
              </div>
              <div class="flex items-start gap-3">
                <div class="w-6 h-6 rounded-full bg-pink-100 text-pink-600 flex items-center justify-center flex-shrink-0 mt-0.5">
                  <UIcon name="i-lucide-check" class="w-4 h-4" />
                </div>
                <span class="text-sm font-medium text-gray-700">Premium Quality Skin & Hair Products</span>
              </div>
              <div class="flex items-start gap-3">
                <div class="w-6 h-6 rounded-full bg-pink-100 text-pink-600 flex items-center justify-center flex-shrink-0 mt-0.5">
                  <UIcon name="i-lucide-check" class="w-4 h-4" />
                </div>
                <span class="text-sm font-medium text-gray-700">Relaxing & Hygienic Atmosphere</span>
              </div>
              <div class="flex items-start gap-3">
                <div class="w-6 h-6 rounded-full bg-pink-100 text-pink-600 flex items-center justify-center flex-shrink-0 mt-0.5">
                  <UIcon name="i-lucide-check" class="w-4 h-4" />
                </div>
                <span class="text-sm font-medium text-gray-700">Tailored Personal Consultations</span>
              </div>
            </div>
            <div class="pt-4">
              <UButton
                to="#contact"
                class="rounded-full bg-gray-900 hover:bg-gray-800 text-white px-6 font-medium"
              >
                Get in Touch
              </UButton>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Services / Offerings Section -->
    <section id="services" class="py-24 bg-gray-50 border-t border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-pink-100/80 text-pink-700 text-xs font-semibold tracking-wide uppercase">
            Our Offerings
          </div>
          <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
            Specialized Beauty & Spa Services
          </h2>
          <p class="text-gray-600 text-lg">
            Discover our comprehensive range of beauty, skincare, and grooming services crafted to perfection.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div
            v-for="(service, index) in servicesList"
            :key="index"
            class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow duration-300 flex flex-col justify-between"
          >
            <div>
              <div class="w-12 h-12 rounded-xl bg-pink-50 text-pink-600 flex items-center justify-center mb-6">
                <UIcon :name="service.icon" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-3">{{ service.name }}</h3>
              <p class="text-gray-600 text-sm leading-relaxed mb-6">{{ service.desc }}</p>
            </div>
            <div class="pt-4 border-t border-gray-100 flex items-center justify-between">
              <span class="text-xs font-semibold uppercase tracking-wider text-pink-600">Available Daily</span>
              <a href="#contact" class="text-sm font-medium text-gray-900 hover:text-pink-600 flex items-center gap-1">
                Book <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
              </a>
            </div>
          </div>
        </div>

        <!-- Categories tags -->
        <div class="mt-16 text-center">
          <p class="text-xs uppercase tracking-wider text-gray-400 font-semibold mb-4">Specialties & Categories</p>
          <div class="flex flex-wrap justify-center gap-2">
            <span
              v-for="(cat, cIdx) in business.categories"
              :key="cIdx"
              class="px-4 py-2 bg-white rounded-full text-xs font-medium text-gray-700 border border-gray-200 shadow-sm"
            >
              {{ cat }}
            </span>
          </div>
        </div>
      </div>
    </section>

    <!-- Why Choose Us -->
    <section class="py-24 bg-white border-t border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-pink-100/80 text-pink-700 text-xs font-semibold tracking-wide uppercase">
            Why Choose Us
          </div>
          <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
            The Beauty Hut Pwd Experience
          </h2>
          <p class="text-gray-600 text-lg">
            Here is why over 500 satisfied clients consistently choose us for their beauty and wellness needs.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div class="p-8 bg-gray-50 rounded-2xl border border-gray-100 space-y-4">
            <div class="w-12 h-12 rounded-xl bg-white text-pink-600 flex items-center justify-center shadow-sm font-bold text-lg">
              01
            </div>
            <h3 class="text-xl font-bold text-gray-900">Skilled & Attentive Staff</h3>
            <p class="text-gray-600 text-sm leading-relaxed">
              Our specialists listen closely to your preferences, ensuring your haircut, facial, or styling matches your exact vision.
            </p>
          </div>
          <div class="p-8 bg-gray-50 rounded-2xl border border-gray-100 space-y-4">
            <div class="w-12 h-12 rounded-xl bg-white text-pink-600 flex items-center justify-center shadow-sm font-bold text-lg">
              02
            </div>
            <h3 class="text-xl font-bold text-gray-900">Relaxing & Clean Environment</h3>
            <p class="text-gray-600 text-sm leading-relaxed">
              Designed for your comfort and peace of mind. Unwind in our spotless, tranquil setting while we take care of your pampering.
            </p>
          </div>
          <div class="p-8 bg-gray-50 rounded-2xl border border-gray-100 space-y-4">
            <div class="w-12 h-12 rounded-xl bg-white text-pink-600 flex items-center justify-center shadow-sm font-bold text-lg">
              03
            </div>
            <h3 class="text-xl font-bold text-gray-900">Consistent Quality</h3>
            <p class="text-gray-600 text-sm leading-relaxed">
              Backed by hundreds of 5-star ratings, our commitment to exceptional customer service and pristine results speaks for itself.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Customer Reviews / Testimonials -->
    <section id="reviews" class="py-24 bg-gray-50 border-t border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-pink-100/80 text-pink-700 text-xs font-semibold tracking-wide uppercase">
            Testimonials
          </div>
          <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
            Loved By Our Clients
          </h2>
          <p class="text-gray-600 text-lg">
            Read authentic feedback from our wonderful regular visitors.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
          <div
            v-for="(review, rIdx) in business.user_reviews"
            :key="rIdx"
            class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 flex flex-col justify-between"
          >
            <div class="space-y-4">
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon
                    v-for="i in review.Rating"
                    :key="i"
                    name="i-lucide-star"
                    class="w-4 h-4 fill-current"
                  />
                </div>
                <span class="text-xs text-gray-400 font-medium">{{ review.When }}</span>
              </div>
              <p class="text-gray-700 text-sm leading-relaxed italic">
                "{{ review.Description }}"
              </p>
            </div>
            <div class="pt-6 mt-6 border-t border-gray-100 flex items-center gap-3">
              <div class="w-10 h-10 rounded-full bg-pink-100 text-pink-700 font-bold flex items-center justify-center text-sm">
                {{ review.Name.charAt(0) }}
              </div>
              <div>
                <span class="font-bold text-sm text-gray-900 block">{{ review.Name }}</span>
                <span class="text-xs text-gray-500">Verified Google Review</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Opening Hours & Location -->
    <section id="hours" class="py-24 bg-white border-t border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
          <!-- Opening Hours -->
          <div class="lg:col-span-6 space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-pink-100/80 text-pink-700 text-xs font-semibold tracking-wide uppercase">
              Schedule
            </div>
            <h2 class="text-3xl font-extrabold text-gray-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-gray-600 text-sm">
              We are open every day of the week to serve you at your convenience.
            </p>
            <div class="bg-gray-50 rounded-2xl p-6 border border-gray-100 space-y-3">
              <div
                v-for="(hours, day) in business.open_hours"
                :key="day"
                class="flex items-center justify-between py-2 border-b border-gray-200/60 last:border-0"
              >
                <span class="font-medium text-gray-900">{{ day }}</span>
                <span class="text-gray-600 text-sm font-semibold">{{ hours[0] }}</span>
              </div>
            </div>
          </div>

          <!-- Location & Visit Us -->
          <div id="contact" class="lg:col-span-6 space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-pink-100/80 text-pink-700 text-xs font-semibold tracking-wide uppercase">
              Location & Contact
            </div>
            <h2 class="text-3xl font-extrabold text-gray-900 tracking-tight">
              Visit Our Salon
            </h2>
            <p class="text-gray-600 text-sm">
              Drop by our salon or get in touch with us to book your next appointment.
            </p>

            <div class="bg-gray-50 rounded-2xl p-6 border border-gray-100 space-y-6">
              <div class="flex items-start gap-4">
                <div class="w-10 h-10 rounded-xl bg-pink-100 text-pink-600 flex items-center justify-center flex-shrink-0 mt-1">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                </div>
                <div>
                  <h4 class="font-bold text-gray-900 mb-1">Address</h4>
                  <p class="text-gray-600 text-sm leading-relaxed">{{ business.address }}</p>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="w-10 h-10 rounded-xl bg-pink-100 text-pink-600 flex items-center justify-center flex-shrink-0 mt-1">
                  <UIcon name="i-lucide-phone" class="w-5 h-5" />
                </div>
                <div>
                  <h4 class="font-bold text-gray-900 mb-1">Phone</h4>
                  <a :href="`tel:${business.phone}`" class="text-pink-600 hover:underline text-sm font-semibold">
                    {{ business.phone }}
                  </a>
                </div>
              </div>

              <div class="pt-4 border-t border-gray-200/60 flex flex-wrap gap-4">
                <UButton
                  :to="`tel:${business.phone}`"
                  icon="i-lucide-phone"
                  class="rounded-full bg-pink-600 hover:bg-pink-700 text-white flex-1"
                >
                  Call Now
                </UButton>
                <UButton
                  to="https://www.google.com/maps/place/Beauty+Hut+Pwd/data=!4m7!3m6!1s0x38dfedc8733ea95b:0xcef3444060e70e71!8m2!3d33.570561!4d73.1422249"
                  target="_blank"
                  icon="i-lucide-map"
                  variant="outline"
                  color="neutral"
                  class="rounded-full flex-1 border-gray-300"
                >
                  Get Directions
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12 pb-12 border-b border-gray-800">
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-full bg-pink-600 flex items-center justify-center text-white font-bold text-lg">
                BH
              </div>
              <span class="text-xl font-bold tracking-tight text-white">{{ business.title }}</span>
            </div>
            <p class="text-gray-400 text-sm leading-relaxed max-w-sm">
              Your premier beauty salon, day spa, and skincare clinic located in Block B PWD Society, Islamabad. Dedicated to professional care and exceptional results.
            </p>
          </div>
          <div class="md:col-span-3 space-y-4">
            <h4 class="text-sm font-bold uppercase tracking-wider text-gray-300">Quick Links</h4>
            <ul class="space-y-2 text-sm text-gray-400">
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>
          <div class="md:col-span-4 space-y-4">
            <h4 class="text-sm font-bold uppercase tracking-wider text-gray-300">Contact Info</h4>
            <p class="text-sm text-gray-400 leading-relaxed">{{ business.address }}</p>
            <p class="text-sm text-gray-400">Phone: <a :href="`tel:${business.phone}`" class="text-pink-400 hover:underline">{{ business.phone }}</a></p>
          </div>
        </div>
        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Powered by Google Reviews &bull; Islamabad, Pakistan</p>
        </div>
      </div>
    </footer>
  </div>
</template>
