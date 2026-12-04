<script setup lang="ts">
/**
 * Beauty Hut Pwd - Production Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind v4.
 */

definePageMeta({
  colorMode: 'light'
})

const business = {
  title: "Beauty Hut Pwd",
  category: "Beauty salon",
  categories: [
    "Beauty salon",
    "Day spa",
    "Eyelash salon",
    "Laser hair removal service",
    "Make-up artist",
    "Nail salon",
    "Skin care clinic",
    "Spa",
    "Hairdresser",
    "Waxing hair removal service"
  ],
  address: "B, house no 45، lane 1, main Main PWD Rd, behind KFC, Block B PWD Society, Islamabad, Pakistan",
  complete_address: {
    borough: "PWD Housing Society Block B PWD Society",
    street: "B, house no 45، lane 1, main Main PWD Rd, behind KFC",
    city: "Islamabad",
    postal_code: "",
    state: "",
    country: "PK"
  },
  phone: "+92 346 8560773",
  review_count: 591,
  review_rating: 4.5,
  reviews_per_rating: {
    "1": 52,
    "2": 8,
    "3": 15,
    "4": 45,
    "5": 471
  },
  latitude: 33.570561,
  longitude: 73.1422249,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeUOeSyVQKGej6nkGhgQx8yj-jiFJJqm9CG2OyVAq_osJibsZbv6Mgdc61xbrpg5qIX4MheRO0sA2lYfFlQbs5iS4aWCYLE2Usa6Smn8d8WN0AIx_NGPR64Pp1hsyvnRQBa6paDrA=w1200-h1600-k-no",
  timezone: "Asia/Karachi",
  place_id: "ChIJW6k-c8jt3zgRcQ7nYEBE884",
  open_hours: {
    "Friday": ["10 AM–9 PM"],
    "Monday": ["10 AM–9 PM"],
    "Saturday": ["10 AM–9 PM"],
    "Sunday": ["10 AM–9 PM"],
    "Thursday": ["10 AM–9 PM"],
    "Tuesday": ["10 AM–9 PM"],
    "Wednesday": ["10 AM–9 PM"]
  },
  about: [
    {
      name: "Accessibility",
      options: [{ name: "Wheelchair accessible seating", enabled: true }]
    }
  ],
  user_reviews: [
    {
      Name: "Aiman Shah",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKvwUj86174mzW-eMp4LM7TTaT1JGYb4Qa41MX04TrswJQpSg=s120-c-rp-mo-br100",
      Rating: 4,
      Description: "Got my wax haircut and blow dry from Saima. She was absolutely amazing and gentle to my Skin and Hair, she listened and understood what I wanted. I absolutely loved her services. The blow dry she gave me Was amazing I was in love with how my hair was looking and she’s really good with the customer service as she listened to what you want. Definitely visit the salon and if you’re getting a haircut, do ask for Saima❤️",
      Images: ["https://lh3.googleusercontent.com/grass-cs/AABkmLe3WKrVWCIiOnExl-Xnr2EcNhCFyCKrbteH3ZDbHkDmqf4lJynb2RDATVdMtvG3FcGgzl_3P83aZ737WfQ-go74bbBhXBv_smDotQoumxwzwrWwQP9HZdu84hZ9e08kwm9txNB4WB1qBns7=w800-k-no"],
      published_at: "2026-10-18T11:01:05.535178Z"
    },
    {
      Name: "Zara Fatima",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocI8pf1H5ENo5m40rH1NhC2ym-lAaXzIWzrZ2Ydw3VoL_aiAWg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a wonderful experience! Madiha did an amazing job with my facial, leaving my skin feeling fresh, clean, and glowing. Muneeba and Radika were also excellent with the manicure and pedicure. They were very professional, friendly, and attentive throughout the services. I am extremely satisfied with the results and would definitely recommend them. Great service and a lovely experience overall! Highly recommended. ❤️",
      Images: null,
      published_at: "2026-11-12T08:48:11.865649Z"
    },
    {
      Name: "Nayyab Farooq Satti",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVCm5PwLiCBeFzeXDuaqrFr2iJ7NwSyv5k1SFUKrO1GWj2Pm-6N=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "I am a regular client of thid beauty aesthetic space. Its a best place to get relax and get tour services done mainly i go for Mani pedi and massage. Treatment i got from mafia, rabecca, mahira and fareeha always commendable. Guys do give it a try.",
      Images: ["https://lh3.googleusercontent.com/grass-cs/AABkmLcqQpXgtBkyf44-pbmb8mA2XOWS0lH-Wx23NUtmolcjn_fTPnsFUtLGVimKT_aWdjrAWIuZoDe4hgDEz89IEnw0ZBtISHx--K3PJEvw914uUbXXIwyAAil6C6VCsKWxjGa1UGRYDXAdyKma=w800-k-no"],
      published_at: "2026-08-19T19:13:00.818982Z"
    },
    {
      Name: "Muskan Sarfaraz",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJm60pkYh23AQsqLGzGv2_csixu-ayD1ga6YXioDNd5NO35TQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "OMG!!!!!I love these Gel Nails (tips) ... madiha have done my nails from pwd branch.. she is so polite and good at her work 🌸💅✨ Thankew Madiha❤️",
      Images: ["https://lh3.googleusercontent.com/grass-cs/AABkmLdlWSgJ52E7fIvEsoum3rfYOBG4W3IMdmrhnbrZB9wyqccq2RyybVsC9mn4-bnCKJGLA20VAe74WTymfsGqQs8VxQifmRcmXPS9W0UiFPEgJ66pX9Vb_v3o9gNLCcyCu2WjISSmzWBSptMK=w800-k-no"],
      published_at: "2026-11-15T16:30:30.168141Z"
    },
    {
      Name: "Shamoona Wajid",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocK94tGUfsIoWr0_jlbZ3tq3Arb3XalL7T34e6Zw0cGgDrEqag=s120-c-rp-mo-br100",
      Rating: 4,
      Description: "Absolutely loved my makeup! ❤️ Asma did an amazing job, creating such a beautiful and flawless look. The makeup was perfectly blended, elegant, and exactly what I wanted. A special shout-out to Summaira for the gorgeous hairstyle. Highly recommended! ❤️✨",
      Images: null,
      published_at: "2026-10-30T10:49:33.052308Z"
    }
  ]
};

// State
const isMenuOpen = ref(false);
const todayDay = ref<string | null>(null);

onMounted(() => {
  try {
    todayDay.value = new Intl.DateTimeFormat('en-US', { 
      weekday: 'long', 
      timeZone: business.timezone 
    }).format(new Date());
  } catch (e) {
    todayDay.value = null;
  }
});

// Computed
const brandStyles = {
  '--brand': '#e11d48', // rose-600
  '--brand-dark': '#be123c', // rose-700
  '--brand-soft': '#fff1f2', // rose-50
  '--brand-ink': '#9f1239', // rose-800
};

const navLinks = [
  { name: 'Home', to: '#home' },
  { name: 'About', to: '#about' },
  { name: 'Services', to: '#services' },
  { name: 'Reviews', to: '#reviews' },
  { name: 'Contact', to: '#contact' },
];

const cleanedPhone = computed(() => business.phone.replace(/\D/g, ''));
const fullAddress = computed(() => {
  const { street, city, state, country } = business.complete_address;
  return [street, city, state, country].filter(Boolean).join(', ').replace(/\|/g, '');
});

const directionsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`;
});

const todayHours = computed(() => {
  if (!todayDay.value) return null;
  return business.open_hours[todayDay.value as keyof typeof business.open_hours] || null;
});

const ratingDistribution = computed(() => {
  const max = Math.max(...Object.values(business.reviews_per_rating).map(Number));
  return Object.entries(business.reviews_per_rating).map(([stars, count]) => ({
    stars: Number(stars),
    count: Number(count),
    width: `${(Number(count) / max) * 100}%`
  })).reverse();
});

const galleryImages = computed(() => {
  const images: { url: string, alt: string }[] = [];
  business.user_reviews.forEach(review => {
    if (review.Images) {
      review.Images.forEach(img => {
        images.push({ url: img, alt: `Service result shared by ${review.Name}` });
      });
    }
  });
  return images.slice(0, 9);
});

// Helpers
const formatDate = (dateStr: string) => {
  return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(new Date(dateStr));
};

const handleImageError = (e: Event) => {
  (e.target as HTMLImageElement).parentElement?.classList.add('hidden');
};

// SEO
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
});

useSeoMeta({
  title: `${business.title} | Professional Beauty Salon in Islamabad`,
  description: `Discover premier beauty treatments at ${business.title} in PWD Society. Expert hair styling, skincare, makeup, and nail services with a 4.5-star rating.`,
  ogTitle: `${business.title} | Beauty & Spa in PWD Society`,
  ogDescription: `Visit Islamabad's top-rated beauty destination for hair, skin, and spa services. Gentle care and professional results guaranteed.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
});

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 });
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 });

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressCountry: business.complete_address.country,
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude,
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    }
  })
]);
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white font-sans text-stone-900 antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:ring-2 focus:ring-(--brand) focus:outline-hidden">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 w-full border-b border-stone-100 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <a href="#home" class="text-xl font-serif font-bold tracking-tight text-stone-900 transition-colors hover:text-(--brand-ink)">
            {{ business.title }}
          </a>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden items-center gap-8 md:flex">
          <template v-for="link in navLinks" :key="link.to">
            <a :href="link.to" class="text-sm font-medium text-stone-600 transition-colors hover:text-(--brand-ink)">
              {{ link.name }}
            </a>
          </template>
          <a :href="`tel:${cleanedPhone}`" class="inline-flex items-center justify-center rounded-full bg-(--brand) px-6 py-2.5 text-sm font-semibold text-white shadow-xs transition-all hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Toggle -->
        <button 
          class="flex size-10 items-center justify-center rounded-md text-stone-600 md:hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <span class="sr-only">Open menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-full bg-white px-4 pb-8 shadow-xl md:hidden">
          <div class="flex flex-col gap-4 py-6">
            <template v-for="link in navLinks" :key="link.to">
              <a 
                :href="link.to" 
                class="text-lg font-medium text-stone-700"
                @click="isMenuOpen = false"
              >
                {{ link.name }}
              </a>
            </template>
            <a :href="`tel:${cleanedPhone}`" class="mt-4 flex h-14 items-center justify-center rounded-xl bg-(--brand) text-lg font-bold text-white shadow-lg">
              Call to Book
            </a>
          </div>
        </div>
      </transition>
    </header>

    <main id="main">
      <!-- Hero -->
      <section id="home" class="relative overflow-hidden bg-stone-50 py-12 md:py-24 scroll-mt-24">
        <div class="mx-auto flex max-w-7xl flex-col gap-12 px-4 sm:px-6 lg:flex-row lg:items-center lg:px-8">
          <div class="max-w-2xl lg:w-1/2">
            <div class="mb-6 inline-flex items-center gap-2 rounded-full bg-(--brand-soft) px-3 py-1 text-sm font-semibold text-(--brand-ink)">
              <UIcon name="i-lucide-star" class="size-4" />
              <span>{{ business.review_rating }} Rating · {{ business.review_count }} Reviews</span>
            </div>
            <h1 class="text-pretty font-serif text-5xl font-bold leading-tight text-stone-900 sm:text-6xl lg:text-7xl">
              {{ business.title }}
            </h1>
            <p class="mt-6 text-pretty text-lg leading-relaxed text-stone-600 sm:text-xl">
              Islamabad's premium destination for comprehensive beauty and wellness services. Located in the heart of PWD Society, we offer expert hair, skin, and spa treatments tailored to your unique needs.
            </p>
            <div class="mt-10 flex flex-wrap gap-4">
              <a :href="`tel:${cleanedPhone}`" class="flex h-14 items-center justify-center rounded-xl bg-(--brand) px-8 text-lg font-bold text-white shadow-md transition-all hover:scale-[1.02] hover:bg-(--brand-dark) active:scale-[0.98]">
                Book Appointment
              </a>
              <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="flex h-14 items-center justify-center rounded-xl border border-stone-200 bg-white px-8 text-lg font-bold text-stone-700 shadow-xs transition-all hover:bg-stone-50 active:scale-[0.98]">
                Get Directions
              </a>
            </div>
            
            <div v-if="todayHours" class="mt-8 flex items-center gap-2 text-sm font-medium text-stone-500">
              <UIcon name="i-lucide-clock" class="size-4 text-(--brand-ink)" />
              <span>Today: {{ todayHours[0] }}</span>
            </div>
          </div>

          <div class="relative lg:w-1/2">
            <div class="aspect-4/5 overflow-hidden rounded-3xl bg-stone-200 shadow-2xl lg:aspect-square">
              <img 
                :src="business.thumbnail" 
                :alt="`${business.title} – Professional Beauty Services`"
                class="size-full object-cover transition-transform duration-700 hover:scale-105"
                width="800"
                height="800"
                fetchpriority="high"
                loading="eager"
                referrerpolicy="no-referrer"
                @error="handleImageError"
              />
            </div>
            <!-- Decorative Badge -->
            <div class="absolute -right-4 bottom-12 hidden rounded-2xl bg-white p-6 shadow-xl lg:block">
              <div class="flex items-center gap-4">
                <div class="flex size-12 items-center justify-center rounded-full bg-(--brand-soft)">
                  <UIcon name="i-lucide-check-circle" class="size-6 text-(--brand-ink)" />
                </div>
                <div>
                  <p class="text-sm font-bold text-stone-900 tracking-tight">Expert Care</p>
                  <p class="text-xs text-stone-500 uppercase tracking-widest">PWD Islamabad</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="border-y border-stone-100 bg-white py-8">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <p class="text-2xl font-bold text-stone-900">{{ business.review_count }}+</p>
              <p class="text-xs font-medium text-stone-500 uppercase tracking-widest">Happy Clients</p>
            </div>
            <div class="text-center">
              <p class="text-2xl font-bold text-stone-900">{{ business.review_rating }}</p>
              <p class="text-xs font-medium text-stone-500 uppercase tracking-widest">Google Rating</p>
            </div>
            <div class="text-center">
              <p class="text-2xl font-bold text-stone-900">Islamabad</p>
              <p class="text-xs font-medium text-stone-500 uppercase tracking-widest">Prime Location</p>
            </div>
            <div class="text-center">
              <p class="text-2xl font-bold text-stone-900">Spa & Clinic</p>
              <p class="text-xs font-medium text-stone-500 uppercase tracking-widest">Day Wellness</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col gap-16 lg:flex-row lg:items-center">
            <div class="lg:w-1/2">
              <h2 class="font-serif text-3xl font-bold text-stone-900 sm:text-4xl">Your Oasis of Calm</h2>
              <div class="mt-8 space-y-6 text-lg leading-relaxed text-stone-600">
                <p>
                  Beauty Hut Pwd is more than just a salon; it's a sanctuary designed to provide professional aesthetic services in a relaxing environment. Our highly skilled team specializes in everything from precision haircuts and blowouts to advanced skincare and medical-grade treatments.
                </p>
                <p>
                  We are committed to using quality products and techniques that are gentle on your skin and hair. Whether you're visiting for a regular manicure or a complete bridal makeover, our experts like Saima and Madiha listen carefully to your needs to deliver results you'll love.
                </p>
              </div>
              
              <ul class="mt-10 space-y-4">
                <template v-for="group in business.about" :key="group.id">
                  <li v-for="opt in group.options.filter(o => o.enabled)" :key="opt.name" class="flex items-center gap-3 text-stone-700">
                    <UIcon name="i-lucide-check" class="size-5 text-(--brand-ink)" />
                    <span class="font-medium">{{ opt.name }}</span>
                  </li>
                </template>
                <li class="flex items-center gap-3 text-stone-700">
                  <UIcon name="i-lucide-check" class="size-5 text-(--brand-ink)" />
                  <span class="font-medium">Located near KFC, PWD Society</span>
                </li>
              </ul>
            </div>
            
            <div class="lg:w-1/2">
              <div class="relative grid grid-cols-2 gap-4">
                <div class="space-y-4 pt-12">
                  <div class="overflow-hidden rounded-2xl bg-stone-100 aspect-3/4">
                    <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLeUOeSyVQKGej6nkGhgQx8yj-jiFJJqm9CG2OyVAq_osJibsZbv6Mgdc61xbrpg5qIX4MheRO0sA2lYfFlQbs5iS4aWCYLE2Usa6Smn8d8WN0AIx_NGPR64Pp1hsyvnRQBa6paDrA=w600-k-no" alt="Salon interior" class="size-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                  </div>
                </div>
                <div class="space-y-4">
                   <div class="overflow-hidden rounded-2xl bg-stone-100 aspect-3/4">
                    <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLdlWSgJ52E7fIvEsoum3rfYOBG4W3IMdmrhnbrZB9wyqccq2RyybVsC9mn4-bnCKJGLA20VAe74WTymfsGqQs8VxQifmRcmXPS9W0UiFPEgJ66pX9Vb_v3o9gNLCcyCu2WjISSmzWBSptMK=w600-k-no" alt="Professional services" class="size-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                  </div>
                   <div class="overflow-hidden rounded-2xl bg-stone-100 aspect-square">
                    <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLcqQpXgtBkyf44-pbmb8mA2XOWS0lH-Wx23NUtmolcjn_fTPnsFUtLGVimKT_aWdjrAWIuZoDe4hgDEz89IEnw0ZBtISHx--K3PJEvw914uUbXXIwyAAil6C6VCsKWxjGa1UGRYDXAdyKma=w600-k-no" alt="Care products" class="size-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="bg-stone-50 py-20 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-16 text-center">
            <h2 class="font-serif text-3xl font-bold text-stone-900 sm:text-4xl">Services & Specialties</h2>
            <p class="mx-auto mt-4 max-w-2xl text-stone-600">Explore our comprehensive range of beauty treatments designed to enhance your natural glow.</p>
          </div>

          <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="cat in business.categories" :key="cat" class="group relative overflow-hidden rounded-2xl bg-white p-8 shadow-xs transition-all hover:shadow-md">
              <div class="mb-4 flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) transition-transform group-hover:scale-110">
                <UIcon :name="cat.includes('Hair') ? 'i-lucide-scissors' : cat.includes('Nail') ? 'i-lucide-sparkles' : 'i-lucide-heart'" class="size-6 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">{{ cat }}</h3>
              <p class="mt-2 text-sm text-stone-500">Expert services delivered by our trained specialists.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length > 0" class="py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-12 flex flex-col justify-between gap-4 md:flex-row md:items-end">
            <div>
              <h2 class="font-serif text-3xl font-bold text-stone-900 sm:text-4xl">Client Results</h2>
              <p class="mt-2 text-stone-600">Photos shared by our guests on Google</p>
            </div>
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-sm font-bold text-(--brand-ink) hover:underline">
              View all photos on Google
            </a>
          </div>
          
          <div class="grid grid-cols-2 gap-4 md:grid-cols-3">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="group relative aspect-square overflow-hidden rounded-2xl bg-stone-100">
              <img 
                :src="img.url" 
                :alt="img.alt" 
                class="size-full object-cover transition-transform duration-500 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="bg-stone-50 py-20 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col gap-16 lg:flex-row">
            <!-- Stats -->
            <div class="lg:w-1/3">
              <h2 class="font-serif text-3xl font-bold text-stone-900 sm:text-4xl">What Our Guests Say</h2>
              <div class="mt-8 flex items-center gap-6">
                <p class="text-6xl font-bold text-stone-900">{{ business.review_rating }}</p>
                <div>
                  <div class="flex gap-1 text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                  </div>
                  <p class="mt-1 text-stone-500 font-medium">{{ business.review_count }} total reviews</p>
                </div>
              </div>

              <div class="mt-10 space-y-4">
                <div v-for="bar in ratingDistribution" :key="bar.stars" class="flex items-center gap-4">
                  <span class="w-4 text-sm font-bold text-stone-700">{{ bar.stars }}</span>
                  <div class="h-2 w-full overflow-hidden rounded-full bg-stone-200">
                    <div class="h-full bg-amber-400" :style="{ width: bar.width }"></div>
                  </div>
                  <span class="w-10 text-right text-sm text-stone-400">{{ bar.count }}</span>
                </div>
              </div>
              
              <a :href="business.link" target="_blank" rel="noopener noreferrer" class="mt-10 inline-flex items-center gap-2 font-bold text-(--brand-ink) hover:underline">
                Read all reviews on Google
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>

            <!-- List -->
            <div class="lg:w-2/3">
              <div class="grid gap-6 sm:grid-cols-2">
                <div v-for="review in business.user_reviews" :key="review.Name" class="flex flex-col rounded-2xl bg-white p-8 shadow-xs">
                  <div class="mb-6 flex items-center gap-4">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" class="border border-stone-100" />
                    <div>
                      <p class="font-bold text-stone-900">{{ review.Name }}</p>
                      <p class="text-xs text-stone-400">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>
                  <div class="mb-4 flex gap-0.5 text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" :class="{ 'fill-current': i <= review.Rating }" />
                  </div>
                  <p class="whitespace-pre-line text-stone-600 line-clamp-6 leading-relaxed">
                    {{ review.Description }}
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours -->
      <section class="py-20">
        <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
          <div class="overflow-hidden rounded-3xl bg-white border border-stone-100 shadow-xl">
            <div class="bg-(--brand-soft) px-8 py-10 text-center">
              <UIcon name="i-lucide-clock" class="mb-4 size-10 text-(--brand-ink)" />
              <h2 class="font-serif text-3xl font-bold text-stone-900">Opening Hours</h2>
              <p class="mt-2 text-stone-600">Visit us at your convenience during our working hours.</p>
            </div>
            <div class="px-8 py-10">
              <div class="space-y-4">
                <div v-for="(hours, day) in business.open_hours" :key="day" 
                  class="flex items-center justify-between py-3 border-b border-stone-50 last:border-0"
                  :class="{ 'text-(--brand-ink) font-bold bg-(--brand-soft)/30 -mx-4 px-4 rounded-lg': todayDay === day }"
                >
                  <span class="text-lg">{{ day }}</span>
                  <div class="text-right">
                    <span v-for="range in hours" :key="range" class="block text-lg">
                      {{ range === 'Closed' ? 'Closed' : range }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us / Contact -->
      <section id="contact" class="bg-stone-900 py-24 text-white scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col gap-16 lg:flex-row">
            <div class="lg:w-1/2">
              <h2 class="font-serif text-4xl font-bold">Visit Beauty Hut</h2>
              <p class="mt-6 text-xl text-stone-400">Professional aesthetics in the heart of Islamabad. Call us today to book your session or find us in PWD Society.</p>
              
              <div class="mt-12 space-y-8">
                <div class="flex gap-6">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-white/10">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold uppercase tracking-widest text-stone-500">Address</p>
                    <p class="mt-2 text-lg leading-relaxed text-stone-200">{{ fullAddress }}</p>
                    <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="mt-2 inline-block font-bold text-(--brand) hover:underline">
                      Get Directions on Maps
                    </a>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-white/10">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold uppercase tracking-widest text-stone-500">Call Us</p>
                    <p class="mt-2 text-2xl font-bold">{{ business.phone }}</p>
                    <a :href="`tel:${cleanedPhone}`" class="mt-2 inline-block font-bold text-(--brand) hover:underline">
                      Click to call
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:w-1/2">
              <div class="aspect-square overflow-hidden rounded-3xl bg-stone-800 shadow-2xl">
                <iframe
                  :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                  class="size-full border-0 grayscale invert brightness-90 contrast-125"
                  loading="lazy"
                  :title="`Map showing ${business.title}`"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white py-12 border-t border-stone-100">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col justify-between gap-12 lg:flex-row">
          <div class="max-w-sm">
            <p class="text-2xl font-serif font-bold text-stone-900">{{ business.title }}</p>
            <p class="mt-4 text-sm text-stone-500 leading-relaxed">
              Premium Beauty Salon and Spa in PWD Society, Islamabad. Specialized in hair, makeup, skin, and nail care for a complete wellness experience.
            </p>
          </div>
          
          <div class="grid grid-cols-2 gap-12 sm:grid-cols-3">
            <div>
              <p class="text-xs font-bold uppercase tracking-widest text-stone-400">Explore</p>
              <ul class="mt-6 space-y-4">
                <li v-for="link in navLinks" :key="link.to">
                  <a :href="link.to" class="text-sm text-stone-600 hover:text-(--brand-ink)">{{ link.name }}</a>
                </li>
              </ul>
            </div>
            <div>
              <p class="text-xs font-bold uppercase tracking-widest text-stone-400">Connect</p>
              <ul class="mt-6 space-y-4">
                <li><a :href="`tel:${cleanedPhone}`" class="text-sm text-stone-600 hover:text-(--brand-ink)">Call {{ business.phone }}</a></li>
                <li><a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="text-sm text-stone-600 hover:text-(--brand-ink)">View Map</a></li>
              </ul>
            </div>
          </div>
        </div>
        
        <div class="mt-16 flex flex-col items-center justify-between gap-6 border-t border-stone-100 pt-8 md:flex-row">
          <p class="text-xs text-stone-400">
            &copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.
          </p>
          <p class="text-xs text-stone-400">
            Photos shared by guests on Google Maps.
          </p>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
/* Custom Serif Stack for a premium look */
@font-face {
  font-family: 'Playfair Display';
  font-style: normal;
  font-weight: 700;
  font-display: swap;
  src: local('Playfair Display Bold'), local('PlayfairDisplay-Bold');
}

.font-serif {
  font-family: 'Playfair Display', ui-serif, Georgia, Cambria, "Times New Roman", Times, serif;
}
</style>
