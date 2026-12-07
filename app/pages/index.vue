<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Business logic
const b = computed(() => live.value || {})
const title = computed(() => b.value?.title || 'Dental Clinic')
const category = computed(() => b.value?.category || 'Dental Clinic')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const address = computed(() => b.value?.address || 'Karachi, Pakistan')

useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `Visit ${title.value} in ${city.value} for professional dental care. Rated ${b.value?.review_rating || 5} stars by our patients.`,
  ogTitle: `${title.value} | ${category.value} in ${city.value}`,
  ogDescription: `Visit ${title.value} in ${city.value} for professional dental care.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

const navOpen = ref(false)
const contactForm = reactive({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function handleSubmit() {
  if (contactForm.website) return // Honeypot
  if (!contactForm.name || !contactForm.email || !contactForm.message) return

  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via the website`)
  const body = encodeURIComponent(`Name: ${contactForm.name}\nEmail: ${contactForm.email}\nPhone: ${contactForm.phone}\n\nMessage:\n${contactForm.message}`)
  const email = b.value?.emails?.[0] || 'info@sistersdental.com'
  
  window.location.href = `mailto:${email}?subject=${subject}&body=${body}`
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-gray-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #075985;">
    <header class="sticky top-0 z-50 border-b border-gray-100 bg-white/80 backdrop-blur-sm">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Global">
        <a href="#hero" class="text-xl font-bold text-(--brand)">{{ title }}</a>
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#services" class="hover:text-(--brand)">Services</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        <UButton href="#contact" class="bg-(--brand) hover:bg-(--brand-dark)">Book Now</UButton>
      </nav>
    </header>

    <main id="hero" class="scroll-mt-20">
      <section class="relative px-6 py-20 md:py-32 bg-(--brand-soft)">
        <div class="mx-auto max-w-7xl grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h1 class="text-5xl md:text-6xl font-extrabold tracking-tight mb-6 text-pretty">{{ title }}</h1>
            <p class="text-lg text-gray-600 mb-8 max-w-lg">Professional, gentle dental care in the heart of {{ city }}. Dedicated to your smile and oral health.</p>
            <div class="flex gap-4">
              <UButton href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) px-8 py-3">Book Appointment</UButton>
              <UButton href="tel:+923063996669" variant="outline" class="text-(--brand-ink)">Call {{ b.phone }}</UButton>
            </div>
          </div>
          <img v-if="b.thumbnail" :src="b.thumbnail" alt="Dental Clinic" class="rounded-2xl shadow-xl w-full h-80 object-cover" loading="eager" referrerpolicy="no-referrer" />
        </div>
      </section>

      <section id="services" class="py-20 mx-auto max-w-7xl px-6 scroll-mt-20">
        <h2 class="text-3xl font-bold mb-12 text-center">Our Services</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div class="p-6 rounded-xl border border-gray-100 hover:border-(--brand-soft) transition-colors bg-gray-50">
            <UIcon name="i-lucide-smile" class="text-(--brand) size-10 mb-4" />
            <h3 class="font-bold mb-2">General Dentistry</h3>
            <p class="text-sm text-gray-600">Comprehensive checkups, cleaning, and routine exams to maintain your dental health.</p>
          </div>
          <div class="p-6 rounded-xl border border-gray-100 hover:border-(--brand-soft) transition-colors bg-gray-50">
            <UIcon name="i-lucide-zap" class="text-(--brand) size-10 mb-4" />
            <h3 class="font-bold mb-2">Restorative Care</h3>
            <p class="text-sm text-gray-600">Advanced treatments including fillings, crowns, and bridges to restore functionality.</p>
          </div>
          <div class="p-6 rounded-xl border border-gray-100 hover:border-(--brand-soft) transition-colors bg-gray-50">
            <UIcon name="i-lucide-sparkles" class="text-(--brand) size-10 mb-4" />
            <h3 class="font-bold mb-2">Cosmetic Dentistry</h3>
            <p class="text-sm text-gray-600">Enhance your smile with our professional whitening and aesthetic treatment options.</p>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20 bg-gray-50 scroll-mt-20">
        <div class="mx-auto max-w-5xl px-6">
          <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="rev in b.user_reviews?.slice(0, 4)" :key="rev.review_id" class="p-6 bg-white rounded-xl shadow-sm border border-gray-100">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="sm" />
                <div>
                  <p class="font-bold text-sm">{{ rev.Name }}</p>
                  <p class="text-xs text-gray-500">{{ rev.When }}</p>
                </div>
              </div>
              <p class="text-sm text-gray-700 italic">{{ rev.text_original || rev.Description }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 mx-auto max-w-7xl px-6 scroll-mt-20">
        <div class="grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <p class="mb-8 text-gray-600">Get in touch with us to book your appointment or for any inquiries regarding our services.</p>
            <div class="space-y-4">
              <p class="flex items-center gap-3 text-gray-700"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ address }}</p>
              <p class="flex items-center gap-3 text-gray-700"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ b.phone }}</p>
            </div>
          </div>
          <form @submit.prevent="handleSubmit" class="space-y-4">
            <input type="hidden" name="website" v-model="contactForm.website" tabindex="-1" aria-hidden="true" />
            <div>
              <label class="block text-sm font-medium mb-1" for="name">Name</label>
              <input v-model="contactForm.name" id="name" required class="w-full p-3 border rounded-lg" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1" for="email">Email</label>
              <input v-model="contactForm.email" id="email" type="email" required class="w-full p-3 border rounded-lg" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1" for="msg">Message</label>
              <textarea v-model="contactForm.message" id="msg" required class="w-full p-3 border rounded-lg" rows="4"></textarea>
            </div>
            <p class="text-xs text-gray-500">This form opens your email app with your message ready to send.</p>
            <UButton type="submit" class="w-full bg-(--brand) hover:bg-(--brand-dark) py-3">Send Enquiry</UButton>
            <p v-if="status === 'success'" class="text-sm text-green-600">Your email app should have opened.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="border-t py-12 text-center text-sm text-gray-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton href="tel:+923063996669" class="grow bg-(--brand)">Call</UButton>
      <UButton href="#contact" class="grow bg-gray-900">Book</UButton>
    </div>
  </div>
</template>
