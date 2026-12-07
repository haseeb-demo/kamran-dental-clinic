<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value)

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Cosmetic Dentist in Karachi`,
  description: `Professional cosmetic dental services in Karachi. Contact us at ${b.value?.phone || ''} for consultations at Hill Park General Hospital area.`,
  ogTitle: `${b.value?.title || 'Dental Clinic'} | Cosmetic Dentist in Karachi`,
  ogDescription: `Professional cosmetic dental services in Karachi. Contact us at ${b.value?.phone || ''} for consultations.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: b.value?.title || 'Dental Clinic',
  twitterDescription: 'Professional cosmetic dental services in Karachi.'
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
    name: b.value?.title,
    telephone: b.value?.phone,
    address: {
      addressLocality: b.value?.complete_address?.city,
      addressCountry: b.value?.complete_address?.country,
      streetAddress: b.value?.complete_address?.street,
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude,
    }
  })
])

const isMobileMenuOpen = ref(false)
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function cleanString(val: unknown) { return typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '' }

function submitContact() {
  if (form.value.website) return
  formStatus.value = 'sending'
  const name = encodeURIComponent(cleanString(form.value.name))
  const email = encodeURIComponent(cleanString(form.value.email))
  const msg = encodeURIComponent(cleanString(form.value.message))
  const phone = encodeURIComponent(cleanString(form.value.phone))
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=Enquiry from ${name} via website&body=Name: ${name}%0AEmail: ${email}%0APhone: ${phone}%0A%0AMessage:%0A${msg}`
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #0f766e;">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#main" class="sr-only">Skip to content</a>
        <span class="font-bold text-xl text-(--brand)">{{ b?.title }}</span>
        <div class="hidden md:flex gap-6">
          <a href="#about" class="text-sm hover:text-(--brand)">About</a>
          <a href="#contact" class="text-sm hover:text-(--brand)">Contact</a>
        </div>
        <UButton :to="`tel:${b?.phone}`" icon="i-lucide-phone" variant="solid" color="teal">Call Now</UButton>
      </nav>
    </header>

    <main id="main" class="max-w-7xl mx-auto px-4 sm:px-6 py-12">
      <section class="py-12 md:py-24 text-center">
        <h1 class="text-4xl md:text-6xl font-bold mb-6 text-gray-900">{{ b?.title }}</h1>
        <p class="text-xl text-gray-600 mb-8 max-w-2xl mx-auto">Expert cosmetic dentistry services committed to your smile in Karachi.</p>
        <div class="flex gap-4 justify-center">
          <UButton to="#contact" variant="solid" size="lg" color="teal">Book Appointment</UButton>
        </div>
      </section>

      <section id="about" class="py-12 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <h2 class="text-3xl font-bold mb-4">About Our Clinic</h2>
          <p class="text-gray-600 leading-relaxed">
            Kamran Dental Clinic provides high-quality cosmetic dental care in the heart of Karachi. 
            Located conveniently within Hill Park General Hospital, we prioritize patient comfort and clinical excellence.
          </p>
        </div>
        <div class="bg-(--brand-soft) p-8 rounded-2xl">
          <div class="font-bold mb-2">Location</div>
          <p class="text-gray-700">{{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</p>
        </div>
      </section>

      <section id="contact" class="py-12 bg-gray-50 rounded-3xl p-8 md:p-16">
        <h2 class="text-3xl font-bold mb-8 text-center">Get in Touch</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <h3 class="font-bold mb-4">Contact Details</h3>
            <p class="mb-4">Phone: {{ b?.phone }}</p>
            <p>Visit us at Hill Park General Hospital, Block 3, Karachi.</p>
          </div>
          <form @submit.prevent="submitContact" class="space-y-4">
            <input type="text" name="website" tabindex="-1" aria-hidden="true" v-model="form.website" class="hidden">
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required class="w-full p-2 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="form.email" type="email" required class="w-full p-2 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required class="w-full p-2 border rounded-md h-32"></textarea>
            </div>
            <button type="submit" class="w-full py-3 bg-(--brand) text-white rounded-md hover:bg-(--brand-dark)">Send via Email</button>
            <p class="text-xs text-gray-500 italic">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="border-t py-8 text-center text-sm text-gray-500">
      &copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 justify-center" icon="i-lucide-phone">Call</UButton>
      <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${b?.latitude},${b?.longitude}`" class="flex-1 justify-center" icon="i-lucide-map-pin" target="_blank">Directions</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
