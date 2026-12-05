`<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded Business Data Fallback
const EMBEDDED_DATA = {
  "longitude": 73.1422249,
  "input_id": "70f3615e-8177-4411-9c60-1d5469a23963",
  "link": "https://www.google.com/maps/place/Beauty+Hut+Pwd/data=!4m7!3m6!1s0x38dfedc8733ea95b:0xcef3444060e70e71!8m2!3d33.570561!4d73.1422249!16s%2Fg%2F11gm9nbwj4!19sChIJW6k-c8jt3zgRcQ7nYEBE884?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  "cid": "14912337834448195185",
  "title": "Beauty Hut Pwd",
  "categories": [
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
  "category": "Beauty salon",
  "address": "B, house no 45، lane 1, main Main PWD Rd, behind KFC, Block B PWD Society, Islamabad, Pakistan",
  "open_hours": {
    "Friday": ["10 AM–9 PM"],
    "Monday": ["10 AM–9 PM"],
    "Saturday": ["10 AM–9 PM"],
    "Sunday": ["10 AM–9 PM"],
    "Thursday": ["10 AM–9 PM"],
    "Tuesday": ["10 AM–9 PM"],
    "Wednesday": ["10 AM–9 PM"]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 346 8560773",
  "plus_code": "H4CR+6V Islamabad, Pakistan",
  "review_count": 591,
  "review_rating": 4.5,
  "reviews_per_rating": {
    "1": 52,
    "2": 8,
    "3": 15,
    "4": 45,
    "5": 471
  },
  "latitude": 33.570561,
  "longtitude": 73.1422249,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLeUOeSyVQKGej6nkGhgQx8yj-jiFJJqm9CG2OyVAq_osJibsZbv6Mgdc61xbrpg5qIX4MheRO0sA2lYfFlQbs5iS4aWCYLE2Usa6Smn8d8WN0AIx_NGPR64Pp1hsyvnRQBa6paDrA=w408-h544-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x38dfedc8733ea95b:0xcef3444060e70e71",
  "street_view_url": "",
  "place_id": "ChIJW6k-c8jt3zgRcQ7nYEBE884",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "115646267163300964146",
    "name": "Beauty Hut Pwd (Owner)",
    "link": "https://www.google.com/maps/contrib/115646267163300964146"
  },
  "complete_address": {
    "borough": "PWD Housing Society Block B PWD Society",
    "street": "B, house no 45، lane 1, main Main PWD Rd, behind KFC",
    "city": "Islamabad",
    "postal_code": "",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": [
    {
      "id": "accessibility",
      "name": "Accessibility",
      "options": [
        {
          "name": "Wheelchair accessible seating",
          "enabled": true
        }
      ]
    }
  ],
  "user_reviews": [
    {
      "Name": "Aiman Shah",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocKvwUj86174mzW-eMp4LM7TTaT1JGYb4Qa41MX04TrswJQpSg=s120-c-rp-mo-br100",
      "Rating": 4,
      "Description": "Got my wax haircut and blow dry from Saima. She was absolutely amazing and gentle to my Skin and Hair, she listened and understood what I wanted. I absolutely loved her services. The blow dry she gave me Was amazing I was in love with how my hair was looking and she’s really good with the customer service as she listened to what you want. Definitely visit the salon and if you’re getting a haircut, do ask for Saima❤️",
      "Images": [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLe3WKrVWCIiOnExl-Xnr2EcNhCFyCKrbteH3ZDbHkDmqf4lJynb2RDATVdMtvG3FcGgzl_3P83aZ737WfQ-go74bbBhXBv_smDotQoumxwzwrWwQP9HZdu84hZ9e08kwm9txNB4WB1qBns7=k-no"
      ],
      "When": "a month ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2pOaVR6TkplRU5CY0RkcFlrUjZXbGhFWld4eGRGRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 4,
      "author_url": "https://www.google.com/maps/contrib/115932079073803207403/reviews?hl=en-US",
      "posted_at_unix_micros": 1792321265535178,
      "updated_at_unix_micros": 1792321265535178,
      "language": "en",
      "translated_lang": "",
      "text_original": "Got my wax haircut and blow dry from Saima. She was absolutely amazing and gentle to my Skin and Hair, she listened and understood what I wanted. I absolutely loved her services. The blow dry she gave me Was amazing I was in love with how my hair was looking and she’s really good with the customer service as she listened to what you want. Definitely visit the salon and if you’re getting a haircut, do ask for Saima❤️",
      "text_translated": "",
      "published_at": "2026-10-18T11:01:05.535178Z"
    },
    {
      "Name": "Zara Fatima",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocI8pf1H5ENo5m40rH1NhC2ym-lAaXzIWzrZ2Ydw3VoL_aiAWg=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I had a wonderful experience! Madiha did an amazing job with my facial, leaving my skin feeling fresh, clean, and glowing. Muneeba and Radika were also excellent with the manicure and pedicure. They were very professional, friendly, and attentive throughout the services. I am extremely satisfied with the results and would definitely recommend them. Great service and a lovely experience overall! Highly recommended. ❤️",
      "Images": null,
      "When": "3 weeks ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2tSb1pDMWlWR1JrVGtaaGIwOUZPUzEyVDBwVlduYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/108360036119470249610/reviews?hl=en-US",
      "posted_at_unix_micros": 1794473291865649,
      "updated_at_unix_micros": 1794473291865649,
      "language": "en",
      "translated_lang": "",
      "text_original": "I had a wonderful experience! Madiha did an amazing job with my facial, leaving my skin feeling fresh, clean, and glowing. Muneeba and Radika were also excellent with the manicure and pedicure. They were very professional, friendly, and attentive throughout the services. I am extremely satisfied with the results and would definitely recommend them. Great service and a lovely experience overall! Highly recommended. ❤️",
      "text_translated": "",
      "published_at": "2026-11-12T08:48:11.865649Z"
    },
    {
      "Name": "Nayyab Farooq Satti",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVCm5PwLiCBeFzeXDuaqrFr2iJ7NwSyv5k1SFUKrO1GWj2Pm-6N=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "I am a regular client of thid beauty aesthetic space. Its a best place to get relax and get tour services done mainly i go for Mani pedi and massage. Treatment i got from mafia, rabecca, mahira and fareeha always commendable. Guys do give it a try.\nJust a suggestion they must need to add a cyticle oil in basic and whitening mani pedi.",
      "Images": [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcqQpXgtBkyf44-pbmb8mA2XOWS0lH-Wx23NUtmolcjn_fTPnsFUtLGVimKT_aWdjrAWIuZoDe4hgDEz89IEnw0ZBtISHx--K3PJEvw914uUbXXIwyAAil6C6VCsKWxjGa1UGRYDXAdyKma=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcEbyrwcWDaztH47ua2PI44sfqzSCRb4rHUkUEdo2AXbY9Q7YRYPIwiQHtYafS6oHUKI-UnBswWGc4F8cdSMVGPNkrOXDG6JwnHln5tgvzcVIXuGfFSUmBGlAXD63l0b7a2L99Hiea2bpk=k-no"
      ],
      "When": "3 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT21WeWVWRklZV0ZPVUV4ck5taEtObXA2TVhCbGNVRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/112834524364492859184/reviews?hl=en-US",
      "posted_at_unix_micros": 1787166780818982,
      "updated_at_unix_micros": 1787166780818982,
      "language": "en",
      "translated_lang": "",
      "text_original": "I am a regular client of thid beauty aesthetic space. Its a best place to get relax and get tour services done mainly i go for Mani pedi and massage. Treatment i got from mafia, rabecca, mahira and fareeha always commendable. Guys do give it a try.\nJust a suggestion they must need to add a cyticle oil in basic and whitening mani pedi.",
      "text_translated": "",
      "published_at": "2026-08-19T19:13:00.818982Z"
    },
    {
      "Name": "Muskan Sarfaraz",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocJm60pkYh23AQsqLGzGv2_csixu-ayD1ga6YXioDNd5NO35TQ=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "OMG!!!!!I love these Gel Nails (tips) ... madiha have done my nails from pwd branch.. she is so polite and good at her work 🌸💅✨ Thankew Madiha❤️",
      "Images": [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLdlWSgJ52E7fIvEsoum3rfYOBG4W3IMdmrhnbrZB9wyqccq2RyybVsC9mn4-bnCKJGLA20VAe74WTymfsGqQs8VxQifmRcmXPS9W0UiFPEgJ66pX9Vb_v3o9gNLCcyCu2WjISSmzWBSptMK=k-no"
      ],
      "When": "2 weeks ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT204eVUwWk5WVmRyYzNCbVZ6QTVWakYyTTBaRldIYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/103592697666135352813/reviews?hl=en-US",
      "posted_at_unix_micros": 1794760230168141,
      "updated_at_unix_micros": 1794760230168141,
      "language": "en",
      "translated_lang": "",
      "text_original": "OMG!!!!!I love these Gel Nails (tips) ... madiha have done my nails from pwd branch.. she is so polite and good at her work 🌸💅✨ Thankew Madiha❤️",
      "text_translated": "",
      "published_at": "2026-11-15T16:30:30.168141Z"
    },
    {
      "Name": "Shamoona Wajid",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocK94tGUfsIoWr0_jlbZ3tq3Arb3XalL7T34e6Zw0cGgDrEqag=s120-c-rp-mo-br100",
      "Rating": 4,
      "Description": "Absolutely loved my makeup! ❤️ Asma did an amazing job, creating such a beautiful and flawless look. The makeup was perfectly blended, elegant, and exactly what I wanted.\n\nA special shout-out to Summaira for the gorgeous hairstyle. She did an amazing job too!\n\nBoth of you did a wonderful job. Highly recommended! ❤️✨",
      "Images": null,
      "When": "a month ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT214YVlXUm1ZVnAwWjNoRGEyaEhUMU5aYUU5NWNGRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 4,
      "author_url": "https://www.google.com/maps/contrib/115100742020816536537/reviews?hl=en-US",
      "posted_at_unix_micros": 1793357373052308,
      "updated_at_unix_micros": 1793357373052308,
      "language": "en",
      "translated_lang": "",
      "text_original": "Absolutely loved my makeup! ❤️ Asma did an amazing job, creating such a beautiful and flawless look. The makeup was perfectly blended, elegant, and exactly what I wanted.\n\nA special shout-out to Summaira for the gorgeous hairstyle. She did an amazing job too!\n\nBoth of you did a wonderful job. Highly recommended! ❤️✨",
      "text_translated": "",
      "published_at": "2026-10-30T10:49:33.052308Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

// Fetch live API data with runtime safety fallback
const { data: apiData } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified business data reactive reference
const b = computed(() => {
  return (apiData.value && typeof apiData.value === 'object') ? apiData.value : EMBEDDED_DATA
})

// Defensive Normalization Helpers
function cleanStr(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeArr<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

function safeNum(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Derived Business Attributes
const businessTitle = computed(() => cleanStr(b.value?.title) || 'Beauty Hut Pwd')
const mainCategory = computed(() => cleanStr(b.value?.category) || 'Beauty Salon')
const rawCategories = computed(() => safeArr<string>(b.value?.categories))
const formattedAddress = computed(() => cleanStr(b.value?.address) || 'Main PWD Rd, behind KFC, Block B PWD Society, Islamabad, Pakistan')
const rawPhone = computed(() => cleanStr(b.value?.phone))
const phoneHref = computed(() => rawPhone.value ? `tel:${rawPhone.value.replace(/[^\d+]/g, '')}` : '')
const mapsLink = computed(() => cleanStr(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessTitle.value + ' ' + formattedAddress.value)}`)
const ratingValue = computed(() => safeNum(b.value?.review_rating) || 4.5)
const totalReviews = computed(() => safeNum(b.value?.review_count) || 591)
const thumbnailImg = computed(() => cleanStr(b.value?.thumbnail))

// Enabled Attributes from about[]
const enabledAttributes = computed(() => {
  const result: string[] = []
  const aboutGroups = safeArr<{ name?: string; options?: Array<{ name?: string; enabled?: boolean }> }>(b.value?.about)
  for (const group of aboutGroups) {
    const opts = safeArr<{ name?: string; enabled?: boolean }>(group?.options)
    for (const opt of opts) {
      if (opt?.enabled && opt?.name) {
        const cleaned = cleanStr(opt.name)
        if (cleaned) result.push(cleaned)
      }
    }
  }
  return result
})

// Service Offerings derived strictly from category list & customer reviews
const serviceCategories = computed(() => {
  const list = rawCategories.value.length ? rawCategories.value : [
    'Beauty salon', 'Day spa', 'Skin care clinic', 'Make-up artist', 'Nail salon', 'Hairdresser', 'Laser hair removal service', 'Waxing hair removal service'
  ]
  const iconsMap: Record<string, string> = {
    'Beauty salon': 'i-lucide-sparkles',
    'Day spa': 'i-lucide-flower-2',
    'Eyelash salon': 'i-lucide-eye',
    'Laser hair removal service': 'i-lucide-zap',
    'Make-up artist': 'i-lucide-palette',
    'Nail salon': 'i-lucide-hand',
    'Skin care clinic': 'i-lucide-heart-pulse',
    'Spa': 'i-lucide-smile',
    'Hairdresser': 'i-lucide-scissors',
    'Waxing hair removal service': 'i-lucide-flame'
  }
  return list.map(cat => ({
    name: cat,
    icon: iconsMap[cat] || 'i-lucide-sparkles'
  }))
})

// Gallery Images from reviews & thumbnail
const galleryImages = computed(() => {
  const images: Array<{ url: string; caption: string; isCustomer: boolean }> = []
  if (thumbnailImg.value) {
    images.push({ url: thumbnailImg.value, caption: 'Salon Ambience & Frontage', isCustomer: false })
  }
  const reviews = safeArr<{ Name?: string; Images?: string[] }>(b.value?.user_reviews)
  for (const rev of reviews) {
    const revImgs = safeArr<string>(rev?.Images)
    for (const imgUrl of revImgs) {
      const cleaned = cleanStr(imgUrl)
      if (cleaned && !images.some(i => i.url === cleaned)) {
        images.push({
          url: cleaned,
          caption: `Photo by client ${cleanStr(rev?.Name) || ''}`.trim(),
          isCustomer: true
        })
      }
    }
  }
  return images.slice(0, 8)
})

// User Reviews processing & deduplication
const reviewsList = computed(() => {
  const rawList = safeArr<{
    review_id?: string
    Name?: string
    ProfilePicture?: string
    Rating?: number
    Description?: string
    text_original?: string
    text_translated?: string
    published_at?: string
    When?: string
  }>(b.value?.user_reviews)

  const seenIds = new Set<string>()
  const result = []

  for (const rev of rawList) {
    const id = cleanStr(rev?.review_id) || cleanStr(rev?.Name) || Math.random().toString()
    if (seenIds.has(id)) continue
    seenIds.add(id)

    const text = cleanStr(rev?.text_original) || cleanStr(rev?.text_translated) || cleanStr(rev?.Description)
    if (!text) continue

    const name = cleanStr(rev?.Name) || 'Valued Client'
    const rating = safeNum(rev?.Rating) || 5
    const profilePic = cleanStr(rev?.ProfilePicture)
    const dateStr = cleanStr(rev?.published_at) ? new Date(rev.published_at!).toLocaleDateString('en-US', { month: 'short', year: 'numeric' }) : (cleanStr(rev?.When) || 'Recent')

    result.push({
      id,
      name,
      rating,
      text,
      profilePic,
      dateStr,
      initials: name.split(' ').map(n => n[0]).join('').toUpperCase().slice(0, 2)
    })
  }

  return result.slice(0, 6)
})

// Rating breakdown statistics
const ratingBreakdown = computed(() => {
  const rawDist = b.value?.reviews_per_rating || {}
  const total = totalReviews.value || 1
  return [5, 4, 3, 2, 1].map(stars => {
    const count = safeNum(rawDist[stars as keyof typeof rawDist]) || 0
    const pct = Math.round((count / total) * 100)
    return { stars, count, pct }
  })
})

// Hours of operation
const hoursList = computed(() => {
  const rawHours = b.value?.open_hours || {}
  const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return daysOrder.map(day => {
    const ranges = safeArr<string>(rawHours[day as keyof typeof rawHours])
    const timeText = ranges.length ? ranges.join(', ') : '10 AM – 9 PM'
    return { day, timeText }
  })
})

// Current day highlighting (SSR Safe)
const currentDayName = ref<string>('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const todayIndex = new Date().getDay()
  currentDayName.value = days[todayIndex]
})

// Mobile menu toggle state
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Contact form reactive state
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const formFeedbackMessage = ref('')

function validateForm() {
  const errors: Record<string, string> = {}
  const nameClean = cleanStr(formState.value.name)
  const emailClean = cleanStr(formState.value.email)
  const msgClean = cleanStr(formState.value.message)

  if (!nameClean) {
    errors.name = 'Please enter your full name.'
  } else if (nameClean.length > 100) {
    errors.name = 'Name must be 100 characters or less.'
  }

  if (!emailClean) {
    errors.email = 'Please enter your email address.'
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(emailClean)) {
    errors.email = 'Please enter a valid email address.'
  } else if (emailClean.length > 254) {
    errors.email = 'Email must be 254 characters or less.'
  }

  if (formState.value.phone && formState.value.phone.length > 30) {
    errors.phone = 'Phone number must be 30 characters or less.'
  }

  if (!msgClean) {
    errors.message = 'Please provide details about your enquiry or requested appointment.'
  } else if (msgClean.length > 2000) {
    errors.message = 'Message must be 2000 characters or less.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleFormSubmit() {
  formStatus.value = 'sending'
  formFeedbackMessage.value = ''

  // Honeypot check
  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your message draft has been prepared.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted errors before submitting.'
    return
  }

  const recipientEmail = 'contact@beautyhutpwd.example'
  const subject = encodeURIComponent(`Enquiry from ${formState.value.name.trim()} via Website`)
  const bodyText = `Name: ${formState.value.name.trim()}
Email: ${formState.value.email.trim()}
Phone: ${formState.value.phone ? formState.value.phone.trim() : 'N/A'}

Message:
${formState.value.message.trim()}`

  const mailtoUrl = `mailto:${recipientEmail}?subject=${subject}&body=${encodeURIComponent(bodyText)}`
  
  if (typeof window !== 'undefined') {
    window.location.href = mailtoUrl
  }

  formStatus.value = 'success'
  formFeedbackMessage.value = 'Your mail app should have opened. If it did not, call us directly at ' + (rawPhone.value || '+92 346 8560773') + '.'
}

// SEO & Metadata setup
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessTitle.value} | Beauty Salon & Day Spa in Islamabad`,
  description: `Experience top-rated beauty care, glowing facials, hair blow dry, gel nails, mani-pedi & spa treatments at ${businessTitle.value} in PWD Society, Islamabad.`,
  ogTitle: `${businessTitle.value} | Beauty Salon & Day Spa in Islamabad`,
  ogDescription: `Top-rated beauty salon & day spa in PWD Housing Society, Islamabad. Professional skin care, hair styling, bridal makeup, gel nails & spa services.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | Beauty Salon & Day Spa in Islamabad`,
  twitterDescription: `Top-rated beauty salon & day spa in PWD Housing Society, Islamabad. Professional skin care, hair styling, gel nails & spa services.`
})

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'HealthAndBeautyBusiness',
    name: businessTitle.value,
    image: thumbnailImg.value || undefined,
    telephone: rawPhone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || b.value?.address || undefined,
      addressLocality: b.value?.complete_address?.city || 'Islamabad',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || undefined,
      longitude: b.value?.longitude || b.value?.longtitude || undefined
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingValue.value,
      reviewCount: totalReviews.value
    }
  })
])

// Mandatory Open Graph Declarations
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
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-800 antialiased font-sans selection:bg-rose-100 selection:text-rose-900 [--brand:#9f1239] [--brand-dark:#881337] [--brand-soft:#fff1f2] [--brand-ink:#9f1239]">
    <!-- Accessibility Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 px-4 py-2 bg-(--brand) text-white font-medium rounded-lg shadow-lg outline-hidden focus:ring-2 focus:ring-rose-400">
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-rose-100 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          
          <!-- Logo & Brand Title -->
          <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-rose-400 rounded-lg p-1">
            <div class="size-11 rounded-full bg-(--brand-soft) border border-rose-200 flex items-center justify-center shrink-0 text-(--brand-ink) font-serif font-bold text-xl group-hover:scale-105 transition-transform">
              BH
            </div>
            <div class="flex flex-col">
              <span class="font-serif font-bold text-xl sm:text-2xl text-slate-900 tracking-tight leading-none group-hover:text-(--brand) transition-colors">
                {{ businessTitle }}
              </span>
              <span class="text-xs font-medium text-rose-600 tracking-wider uppercase mt-1">
                {{ mainCategory }} • PWD Islamabad
              </span>
            </div>
          </a>

          <!-- Desktop Navigation Anchors -->
          <nav class="hidden md:flex items-center gap-8" aria-label="Main Navigation">
            <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors py-2 border-b-2 border-transparent hover:border-(--brand)">About</a>
            <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors py-2 border-b-2 border-transparent hover:border-(--brand)">Services</a>
            <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors py-2 border-b-2 border-transparent hover:border-(--brand)">Reviews</a>
            <a href="#gallery" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors py-2 border-b-2 border-transparent hover:border-(--brand)">Gallery</a>
            <a href="#hours" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors py-2 border-b-2 border-transparent hover:border-(--brand)">Hours</a>
            <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors py-2 border-b-2 border-transparent hover:border-(--brand)">Contact</a>
          </nav>

          <!-- Desktop CTA Action -->
          <div class="hidden md:flex items-center gap-4">
            <a 
              v-if="phoneHref" 
              :href="phoneHref" 
              class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-sm hover:shadow-md transition-all active:scale-95 focus:outline-hidden focus:ring-2 focus:ring-rose-400 focus:ring-offset-2"
            >
              <UIcon name="i-lucide-phone-call" class="size-4 shrink-0" />
              <span>Call Salon</span>
            </a>
          </div>

          <!-- Mobile Hamburger Menu Button -->
          <div class="flex md:hidden">
            <button 
              type="button" 
              class="inline-flex items-center justify-center p-2 rounded-lg text-slate-700 hover:text-(--brand) hover:bg-rose-50 focus:outline-hidden focus:ring-2 focus:ring-rose-400"
              :aria-expanded="isMobileMenuOpen"
              aria-controls="mobile-menu"
              aria-label="Toggle navigation menu"
              @click="toggleMobileMenu"
            >
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Accessible Mobile Navigation Drawer -->
      <transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-2" 
        enter-to-class="opacity-100 translate-y-0" 
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-rose-100 px-4 pt-3 pb-6 space-y-3">
          <a href="#about" @click="closeMobileMenu" class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:text-(--brand) hover:bg-rose-50">About Salon</a>
          <a href="#services" @click="closeMobileMenu" class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:text-(--brand) hover:bg-rose-50">Services & Treatments</a>
          <a href="#reviews" @click="closeMobileMenu" class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:text-(--brand) hover:bg-rose-50">Client Reviews</a>
          <a href="#gallery" @click="closeMobileMenu" class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:text-(--brand) hover:bg-rose-50">Photo Gallery</a>
          <a href="#hours" @click="closeMobileMenu" class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:text-(--brand) hover:bg-rose-50">Opening Hours</a>
          <a href="#contact" @click="closeMobileMenu" class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:text-(--brand) hover:bg-rose-50">Location & Contact</a>
          <div class="pt-2">
            <a 
              v-if="phoneHref" 
              :href="phoneHref" 
              class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-sm"
            >
              <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
              <span>Call {{ rawPhone }}</span>
            </a>
          </div>
        </div>
      </transition>
    </header>

    <!-- Main Content Area -->
    <main id="main-content">
      
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden bg-gradient-to-b from-rose-50/60 via-white to-slate-50 pt-12 pb-16 lg:pt-20 lg:pb-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Hero Left Column Text -->
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-rose-100/80 border border-rose-200 text-(--brand-ink) text-xs sm:text-sm font-semibold tracking-wide">
                <UIcon name="i-lucide-sparkles" class="size-4 shrink-0 text-rose-600" />
                <span>Premier Aesthetics & Beauty Destination</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-slate-900 tracking-tight leading-tight text-balance">
                Your Sanctuary for Gentle, Radiant Beauty in Islamabad
              </h1>
              
              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed text-pretty">
                Welcome to {{ businessTitle }}. Located on Main PWD Road, behind KFC, we specialize in soothing facials, precision haircuts & blow dry, glamorous gel nails, relaxing mani-pedis, and customized skincare treatments.
              </p>

              <!-- Star Rating Trust Badge -->
              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <div class="flex items-center gap-1.5 bg-white px-4 py-2 rounded-2xl shadow-xs border border-rose-100">
                  <div class="flex text-amber-400">
                    <UIcon v-for="s in 5" :key="s" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                  </div>
                  <span class="font-bold text-slate-900 text-base ml-1">{{ ratingValue }}</span>
                  <span class="text-xs text-slate-500">({{ totalReviews }} reviews)</span>
                </div>
                
                <div v-if="enabledAttributes.length" class="inline-flex items-center gap-2 text-sm text-slate-700 bg-white/80 px-3.5 py-2 rounded-2xl border border-rose-100">
                  <UIcon name="i-lucide-accessibility" class="size-4 text-emerald-600 shrink-0" />
                  <span>{{ enabledAttributes[0] }}</span>
                </div>
              </div>

              <!-- Hero CTAs -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a 
                  v-if="phoneHref" 
                  :href="phoneHref" 
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-full text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md hover:shadow-lg transition-all active:scale-98 focus:outline-hidden focus:ring-2 focus:ring-rose-400"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" />
                  <span>Call {{ rawPhone || 'To Book' }}</span>
                </a>
                
                <a 
                  :href="mapsLink" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-full text-base font-semibold text-slate-700 bg-white border border-slate-200 hover:bg-slate-50 shadow-xs hover:shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-rose-400"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-rose-600 shrink-0" />
                  <span>Get Directions</span>
                </a>
              </div>
            </div>

            <!-- Hero Right Column Image Composition -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl border-4 border-white bg-rose-100">
                  <img 
                    v-if="thumbnailImg" 
                    :src="thumbnailImg" 
                    :alt="`${businessTitle} storefront and salon entrance in PWD Society`" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                  />
                  <div v-else class="w-full h-full flex items-center justify-center bg-rose-100 text-rose-800 p-8 text-center">
                    <UIcon name="i-lucide-sparkles" class="size-20 opacity-40 mb-2" />
                  </div>
                </div>

                <!-- Floating Quote Card -->
                <div class="absolute -bottom-6 -left-6 max-w-xs bg-white/95 backdrop-blur-md p-4 rounded-2xl shadow-xl border border-rose-100 hidden sm:block">
                  <div class="flex items-center gap-3">
                    <div class="size-10 rounded-full bg-rose-100 flex items-center justify-center text-rose-700 font-bold text-sm shrink-0">
                      ZF
                    </div>
                    <div>
                      <p class="text-xs text-slate-700 font-medium line-clamp-2">"Fresh, clean, and glowing skin after my facial!"</p>
                      <p class="text-[10px] text-slate-500 font-semibold mt-0.5">— Verified Client Review</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-white border-y border-rose-100 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-serif font-bold text-(--brand-ink)">{{ ratingValue }} / 5.0</div>
              <div class="text-xs font-medium text-slate-500 uppercase tracking-wider mt-1">Average Review Score</div>
            </div>

            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-serif font-bold text-(--brand-ink)">{{ totalReviews }}+</div>
              <div class="text-xs font-medium text-slate-500 uppercase tracking-wider mt-1">Happy Clients</div>
            </div>

            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-serif font-bold text-(--brand-ink)">10 AM – 9 PM</div>
              <div class="text-xs font-medium text-slate-500 uppercase tracking-wider mt-1">Open All 7 Days</div>
            </div>

            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-serif font-bold text-(--brand-ink)">PWD Society</div>
              <div class="text-xs font-medium text-slate-500 uppercase tracking-wider mt-1">Islamabad Location</div>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 lg:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-rose-600 font-semibold text-sm uppercase tracking-wider">
                <UIcon name="i-lucide-flower-2" class="size-4" />
                <span>About Beauty Hut PWD</span>
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
                A Dedicated Aesthetic & Pampering Salon Experience
              </h2>
              
              <p class="text-slate-600 leading-relaxed text-base sm:text-lg">
                At {{ businessTitle }}, we believe that high-quality beauty care should be attentive, gentle, and tailored to your personal aesthetic goals. Located conveniently behind KFC on Main PWD Road in Islamabad, our salon offers a welcoming haven for all your daily pampering and special occasion beauty needs.
              </p>
              
              <p class="text-slate-600 leading-relaxed text-base sm:text-lg">
                Whether you visit us for a refreshing facial, manicures and pedicures, expert waxing, or flawless hair styling and bridal makeup, our skilled aesthetic team takes pride in polite customer service and meticulous attention to detail.
              </p>

              <!-- Feature Bullet Points -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3 p-3.5 rounded-xl bg-rose-50/70 border border-rose-100">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-rose-600 shrink-0 mt-0.5" />
                  <span class="text-sm font-semibold text-slate-800">Attentive & Gentle Staff</span>
                </div>
                <div class="flex items-start gap-3 p-3.5 rounded-xl bg-rose-50/70 border border-rose-100">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-rose-600 shrink-0 mt-0.5" />
                  <span class="text-sm font-semibold text-slate-800">Full Beauty & Spa Menu</span>
                </div>
                <div class="flex items-start gap-3 p-3.5 rounded-xl bg-rose-50/70 border border-rose-100">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-rose-600 shrink-0 mt-0.5" />
                  <span class="text-sm font-semibold text-slate-800">Clean & Hygienic Space</span>
                </div>
                <div class="flex items-start gap-3 p-3.5 rounded-xl bg-rose-50/70 border border-rose-100">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-rose-600 shrink-0 mt-0.5" />
                  <span class="text-sm font-semibold text-slate-800">Wheelchair Accessible</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-gradient-to-br from-rose-100 to-amber-50 p-8 sm:p-10 rounded-3xl border border-rose-200 shadow-sm relative">
                <UIcon name="i-lucide-quote" class="size-16 text-rose-200 absolute top-6 right-6 pointer-events-none" />
                <h3 class="text-xl font-serif font-bold text-slate-900 mb-4">What Our Clients Highlight</h3>
                
                <ul class="space-y-4 text-slate-700 text-sm sm:text-base">
                  <li class="flex items-start gap-3">
                    <span class="size-2 rounded-full bg-rose-500 mt-2 shrink-0"></span>
                    <span><strong>Relaxing Facials:</strong> Skin feeling fresh, deeply cleaned, and naturally glowing.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <span class="size-2 rounded-full bg-rose-500 mt-2 shrink-0"></span>
                    <span><strong>Mani-Pedi & Massage:</strong> Highly praised treatment routines for hands, feet, and muscle relaxation.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <span class="size-2 rounded-full bg-rose-500 mt-2 shrink-0"></span>
                    <span><strong>Hair Care & Styling:</strong> Gentle blow drys, precision haircuts, and elegant event hairstyles.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <span class="size-2 rounded-full bg-rose-500 mt-2 shrink-0"></span>
                    <span><strong>Gel Nails & Tips:</strong> Long-lasting nail art and neat gel tip extensions.</span>
                  </li>
                </ul>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES OFFERED SECTION -->
      <section id="services" class="py-16 lg:py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 text-rose-600 font-semibold text-sm uppercase tracking-wider">
              <UIcon name="i-lucide-sparkles" class="size-4" />
              <span>Our Specialties</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
              Comprehensive Salon & Aesthetic Services
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Explore our full suite of professional services available for daily care, aesthetic maintenance, and special event styling.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="service in serviceCategories" 
              :key="service.name"
              class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs hover:shadow-md transition-all group hover:-translate-y-1"
            >
              <div class="size-12 rounded-xl bg-rose-50 text-(--brand-ink) flex items-center justify-center mb-5 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-2 group-hover:text-(--brand) transition-colors">
                {{ service.name }}
              </h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Professional {{ service.name.toLowerCase() }} performed by trained salon technicians prioritizing comfort, hygiene, and lasting results.
              </p>
            </div>
          </div>

          <!-- Service Booking CTA Banner -->
          <div class="mt-12 p-8 rounded-3xl bg-white border border-rose-100 shadow-sm flex flex-col md:flex-row items-center justify-between gap-6 text-center md:text-left">
            <div>
              <h3 class="text-xl font-serif font-bold text-slate-900">Need specific service pricing or an appointment?</h3>
              <p class="text-slate-600 text-sm mt-1">Call our desk directly to discuss your preferred timing and custom beauty requirements.</p>
            </div>
            <a 
              v-if="phoneHref" 
              :href="phoneHref" 
              class="inline-flex items-center gap-2 px-6 py-3 rounded-full font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shrink-0 shadow-sm"
            >
              <UIcon name="i-lucide-phone" class="size-4" />
              <span>Call {{ rawPhone }}</span>
            </a>
          </div>

        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section v-if="galleryImages.length >= 2" id="gallery" class="py-16 lg:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 text-rose-600 font-semibold text-sm uppercase tracking-wider">
              <UIcon name="i-lucide-camera" class="size-4" />
              <span>Real Visual Highlights</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
              Salon Ambience & Real Client Results
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Authentic photographs from our salon and photos shared directly by our satisfied clients.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx" 
              class="group relative aspect-4/3 sm:aspect-square rounded-2xl overflow-hidden bg-slate-100 border border-slate-200 shadow-xs"
            >
              <img 
                :src="img.url" 
                :alt="img.caption" 
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <span class="text-xs font-medium text-white/90 bg-black/40 backdrop-blur-xs px-2.5 py-1 rounded-md">
                  {{ img.caption }}
                </span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section v-if="reviewsList.length" id="reviews" class="py-16 lg:py-24 bg-rose-50/50 border-t border-rose-100 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <!-- Reviews Header & Rating Summary -->
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center mb-16">
            <div class="lg:col-span-6 space-y-4 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 text-rose-600 font-semibold text-sm uppercase tracking-wider">
                <UIcon name="i-lucide-star" class="size-4" />
                <span>Selected Client Feedback</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
                Trusted & Loved by Hundreds of Local Clients
              </h2>
              <p class="text-slate-600 text-base sm:text-lg">
                Read authentic experience stories from regular visitors and guests at {{ businessTitle }}.
              </p>
            </div>

            <!-- Aggregate Rating Card -->
            <div class="lg:col-span-6 bg-white p-6 sm:p-8 rounded-3xl border border-rose-100 shadow-sm">
              <div class="flex flex-col sm:flex-row items-center gap-6">
                <div class="text-center shrink-0">
                  <div class="text-5xl font-serif font-bold text-slate-900">{{ ratingValue }}</div>
                  <div class="flex text-amber-400 justify-center my-2">
                    <UIcon v-for="s in 5" :key="s" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                  </div>
                  <div class="text-xs text-slate-500 font-medium">Based on {{ totalReviews }} Google Reviews</div>
                </div>

                <div class="w-full space-y-2 border-t sm:border-t-0 sm:border-l border-slate-100 pt-4 sm:pt-0 sm:pl-6">
                  <div v-for="row in ratingBreakdown" :key="row.stars" class="flex items-center gap-3 text-xs">
                    <span class="w-12 font-semibold text-slate-600 shrink-0">{{ row.stars }} Star</span>
                    <div class="w-full bg-slate-100 h-2 rounded-full overflow-hidden">
                      <div class="bg-amber-400 h-full rounded-full" :style="{ width: `${row.pct}%` }"></div>
                    </div>
                    <span class="w-8 text-right text-slate-400 shrink-0">{{ row.count }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="rev in reviewsList" 
              :key="rev.id" 
              class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-400">
                    <UIcon v-for="s in rev.rating" :key="s" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                  </div>
                  <span class="text-xs text-slate-400 font-medium">{{ rev.dateStr }}</span>
                </div>

                <p class="text-slate-700 text-sm leading-relaxed italic">
                  "{{ rev.text }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-6 mt-6 border-t border-slate-100">
                <img 
                  v-if="rev.profilePic" 
                  :src="rev.profilePic" 
                  :alt="`${rev.name}'s profile photo`"
                  class="size-10 rounded-full object-cover shrink-0"
                  loading="lazy"
                  decoding="async"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="size-10 rounded-full bg-rose-100 text-rose-800 font-bold text-xs flex items-center justify-center shrink-0">
                  {{ rev.initials }}
                </div>
                <div>
                  <h3 class="text-sm font-bold text-slate-900 leading-none">{{ rev.name }}</h3>
                  <span class="text-[11px] text-slate-400 font-medium">Verified Local Client</span>
                </div>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 lg:py-24 bg-white scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6">
          
          <div class="text-center mb-12 space-y-4">
            <div class="inline-flex items-center gap-2 text-rose-600 font-semibold text-sm uppercase tracking-wider">
              <UIcon name="i-lucide-clock" class="size-4" />
              <span>Salon Schedule</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
              Weekly Opening Hours
            </h2>
            <p class="text-slate-600 text-base">
              We welcome clients 7 days a week from morning until evening.
            </p>
          </div>

          <div class="bg-slate-50 rounded-3xl border border-slate-200 overflow-hidden shadow-xs">
            <div class="divide-y divide-slate-200">
              <div 
                v-for="item in hoursList" 
                :key="item.day"
                class="flex items-center justify-between p-4 sm:px-8 text-sm sm:text-base transition-colors"
                :class="currentDayName === item.day ? 'bg-rose-100/70 font-semibold text-rose-950' : 'text-slate-700'"
              >
                <div class="flex items-center gap-3">
                  <span class="font-medium min-w-28 sm:min-w-36">{{ item.day }}</span>
                  <UBadge v-if="currentDayName === item.day" color="rose" variant="subtle" size="xs">
                    Today
                  </UBadge>
                </div>
                <div class="font-mono text-slate-900 text-sm sm:text-base">
                  {{ item.timeText }}
                </div>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS SECTION -->
      <section class="py-16 lg:py-24 bg-slate-50 border-t border-slate-200/80">
        <div class="max-w-4xl mx-auto px-4 sm:px-6">
          
          <div class="text-center mb-12 space-y-4">
            <div class="inline-flex items-center gap-2 text-rose-600 font-semibold text-sm uppercase tracking-wider">
              <UIcon name="i-lucide-help-circle" class="size-4" />
              <span>Got Questions?</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details class="group bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-slate-900 text-lg">
                <span>Where is {{ businessTitle }} located in Islamabad?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform shrink-0" />
              </summary>
              <p class="text-slate-600 text-sm mt-3 leading-relaxed">
                We are located at B, house no 45, lane 1, main Main PWD Rd, behind KFC, Block B PWD Society, Islamabad, Pakistan.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-slate-900 text-lg">
                <span>Do I need to book an appointment in advance?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform shrink-0" />
              </summary>
              <p class="text-slate-600 text-sm mt-3 leading-relaxed">
                Walk-ins are welcome, but we recommend booking an appointment by calling {{ rawPhone || 'our salon desk' }} to minimize your waiting time for specialized services like facials, hair blow dry, or manicures.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-slate-900 text-lg">
                <span>What services do you offer?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform shrink-0" />
              </summary>
              <p class="text-slate-600 text-sm mt-3 leading-relaxed">
                Our services include facial skin treatments, mani-pedi & massage, hair styling & blow dry, gel nail extensions, waxing, makeup, and laser hair removal services.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-slate-900 text-lg">
                <span>Is the salon wheelchair accessible?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform shrink-0" />
              </summary>
              <p class="text-slate-600 text-sm mt-3 leading-relaxed">
                Yes, {{ businessTitle }} features wheelchair accessible seating for our guests.
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- LOCATION & CONTACT SECTION -->
      <section id="contact" class="py-16 lg:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Info & Map Left Column -->
            <div class="lg:col-span-6 space-y-8">
              <div>
                <div class="inline-flex items-center gap-2 text-rose-600 font-semibold text-sm uppercase tracking-wider mb-2">
                  <UIcon name="i-lucide-map-pin" class="size-4" />
                  <span>Visit Our Salon</span>
                </div>
                <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
                  Location & Contact Details
                </h2>
                <p class="text-slate-600 text-base mt-2">
                  Get in touch with us for queries or directions to our PWD Society location.
                </p>
              </div>

              <!-- Contact Cards -->
              <div class="space-y-4">
                <div class="flex items-start gap-4 p-4 rounded-2xl bg-slate-50 border border-slate-200">
                  <div class="size-10 rounded-xl bg-rose-100 text-rose-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Address</h3>
                    <p class="text-slate-600 text-sm mt-0.5">{{ formattedAddress }}</p>
                    <a :href="mapsLink" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1 text-xs font-semibold text-rose-700 hover:underline mt-2">
                      <span>Open in Google Maps</span>
                      <UIcon name="i-lucide-external-link" class="size-3" />
                    </a>
                  </div>
                </div>

                <div v-if="rawPhone" class="flex items-start gap-4 p-4 rounded-2xl bg-slate-50 border border-slate-200">
                  <div class="size-10 rounded-xl bg-rose-100 text-rose-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Phone Number</h3>
                    <p class="text-slate-600 text-sm mt-0.5">{{ rawPhone }}</p>
                    <a :href="phoneHref" class="inline-flex items-center gap-1 text-xs font-semibold text-rose-700 hover:underline mt-2">
                      <span>Call directly</span>
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-2xl bg-slate-50 border border-slate-200">
                  <div class="size-10 rounded-xl bg-rose-100 text-rose-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Working Hours</h3>
                    <p class="text-slate-600 text-sm mt-0.5">Monday – Sunday: 10:00 AM – 9:00 PM</p>
                  </div>
                </div>
              </div>

              <!-- Google Maps Iframe -->
              <div class="aspect-16/9 rounded-2xl overflow-hidden border border-slate-200 shadow-sm bg-slate-100">
                <iframe 
                  title="Beauty Hut PWD Google Maps Location"
                  width="100%" 
                  height="100%" 
                  style="border:0" 
                  loading="lazy" 
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  src="https://maps.google.com/maps?q=33.570561,73.1422249&z=16&output=embed"
                ></iframe>
              </div>
            </div>

            <!-- Client Contact Form Right Column -->
            <div class="lg:col-span-6 bg-white p-8 sm:p-10 rounded-3xl border border-rose-100 shadow-sm">
              <h3 class="text-2xl font-serif font-bold text-slate-900 mb-2">Send an Enquiry</h3>
              <p class="text-slate-600 text-sm mb-6">
                Fill in your details below. Submitting this form prepares a pre-filled draft message in your default mail application.
              </p>

              <form @submit.prevent="handleFormSubmit" class="space-y-4" novalidate>
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" name="website" v-model="formState.website" tabindex="-1" autocomplete="off" />
                </div>

                <!-- Name Field -->
                <div>
                  <label for="form-name" class="block text-sm font-semibold text-slate-700 mb-1">
                    Full Name <span class="text-rose-600">*</span>
                  </label>
                  <input 
                    id="form-name"
                    v-model="formState.name"
                    type="text"
                    autocomplete="name"
                    maxlength="100"
                    required
                    :aria-invalid="!!formErrors.name"
                    aria-describedby="name-error"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500 text-slate-900 text-sm transition-colors"
                    placeholder="e.g. Zara Fatima"
                  />
                  <p v-if="formErrors.name" id="name-error" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.name }}</p>
                </div>

                <!-- Email Field -->
                <div>
                  <label for="form-email" class="block text-sm font-semibold text-slate-700 mb-1">
                    Email Address <span class="text-rose-600">*</span>
                  </label>
                  <input 
                    id="form-email"
                    v-model="formState.email"
                    type="email"
                    autocomplete="email"
                    maxlength="254"
                    required
                    :aria-invalid="!!formErrors.email"
                    aria-describedby="email-error"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500 text-slate-900 text-sm transition-colors"
                    placeholder="name@example.com"
                  />
                  <p v-if="formErrors.email" id="email-error" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.email }}</p>
                </div>

                <!-- Phone Field -->
                <div>
                  <label for="form-phone" class="block text-sm font-semibold text-slate-700 mb-1">
                    Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                  </label>
                  <input 
                    id="form-phone"
                    v-model="formState.phone"
                    type="tel"
                    autocomplete="tel"
                    maxlength="30"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500 text-slate-900 text-sm transition-colors"
                    placeholder="+92 300 1234567"
                  />
                  <p v-if="formErrors.phone" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.phone }}</p>
                </div>

                <!-- Message Field -->
                <div>
                  <label for="form-message" class="block text-sm font-semibold text-slate-700 mb-1">
                    Your Enquiry or Preferred Services <span class="text-rose-600">*</span>
                  </label>
                  <textarea 
                    id="form-message"
                    v-model="formState.message"
                    rows="4"
                    maxlength="2000"
                    required
                    :aria-invalid="!!formErrors.message"
                    aria-describedby="message-error"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500 text-slate-900 text-sm transition-colors resize-y"
                    placeholder="Tell us what beauty treatment or time slot you are interested in..."
                  ></textarea>
                  <p v-if="formErrors.message" id="message-error" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.message }}</p>
                </div>

                <!-- Form Notice -->
                <p class="text-xs text-slate-500 leading-relaxed">
                  Notice: This form opens your device's email application with your pre-filled message ready to send.
                </p>

                <!-- Feedback Message -->
                <div 
                  v-if="formFeedbackMessage" 
                  aria-live="polite"
                  class="p-4 rounded-xl text-sm font-medium"
                  :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-rose-50 text-rose-800 border border-rose-200'"
                >
                  {{ formFeedbackMessage }}
                </div>

                <!-- Submit Button -->
                <button 
                  type="submit" 
                  :disabled="formStatus === 'sending'"
                  class="w-full py-4 px-6 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md hover:shadow-lg transition-all active:scale-98 disabled:opacity-50 min-h-[44px] flex items-center justify-center gap-2"
                >
                  <UIcon name="i-lucide-send" class="size-4 shrink-0" />
                  <span>Prepare Email Message</span>
                </button>

              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-300 pt-16 pb-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 pb-12 border-b border-slate-800">
          
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-full bg-rose-900/50 border border-rose-700 flex items-center justify-center text-rose-300 font-serif font-bold text-lg">
                BH
              </div>
              <span class="font-serif font-bold text-xl text-white tracking-tight">
                {{ businessTitle }}
              </span>
            </div>
            <p class="text-slate-400 text-sm max-w-sm leading-relaxed">
              Your trusted beauty salon and day spa in PWD Housing Society, Islamabad. Quality facials, skin clinic treatments, hair care, gel nails & aesthetic pampering.
            </p>
          </div>

          <div class="space-y-3">
            <h3 class="text-sm font-bold text-white uppercase tracking-wider">Quick Navigation</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Salon</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Location & Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h3 class="text-sm font-bold text-white uppercase tracking-wider">Location</h3>
            <p class="text-sm text-slate-400 leading-relaxed">
              {{ formattedAddress }}
            </p>
            <p v-if="rawPhone" class="text-sm text-rose-300 font-medium">
              Phone: {{ rawPhone }}
            </p>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>Designed for excellence & client comfort in Islamabad, PK.</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-rose-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center gap-3">
      <a 
        v-if="phoneHref" 
        :href="phoneHref" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl text-sm font-bold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs active:scale-95"
      >
        <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
        <span>Call Salon</span>
      </a>

      <a 
        :href="mapsLink" 
        target="_blank" 
        rel="noopener noreferrer" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl text-sm font-bold text-slate-800 bg-rose-50 border border-rose-200 hover:bg-rose-100 shadow-xs active:scale-95"
      >
        <UIcon name="i-lucide-map-pin" class="size-4 text-rose-700 shrink-0" />
        <span>Directions</span>
      </a>
    </div>

  </div>
</template>`
