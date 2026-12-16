<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

const { data: live } = await useFetch('/api/info.json', { default: () => null })

const b = computed(() => live.value)

definePageMeta({ colorMode: 'light' })

useSeoMeta({
  title: `${b.value?.title || 'Legal Services'} | Lawyers Association in Lahore`,
  description: 'Professional legal advocacy services based in Lahore. Committed to excellence and providing expert legal support.',
  ogTitle: `${b.value?.title || 'Legal Services'} | Lawyers Association in Lahore`,
  ogDescription: 'Expert legal advocacy and association services. Serving clients with professionalism and dedication.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Legal Services'}`,
  twitterDescription: 'Professional legal advocacy and support.'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMobileMenuOpen = ref(false)

const contactForm = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'success' | 'error'>('idle')

const submitEmail = () => {
  if (contactForm.value.website) return
  const { name, email, phone, message } = contactForm.value
  if (!name || !email || !message) return
  
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${encodeURIComponent('Enquiry via website')}&body=${encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'N/A'}\n\nMessage:\n${message}`)}`
  window.location.href = mailto
  formStatus.value = 'success'
}

const safeArray = (arr: any) => Array.isArray(arr) ? arr : []
const reviews = computed(() => safeArray(b.value?.user_reviews).filter(r => r.Description || r.text_original))

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

onMounted(() => {
  document.documentElement.style.setProperty('--brand', '#1a365d')
  document.documentElement.style.setProperty('--brand-dark', '#0f2040')
  document.documentElement.style.setProperty('--brand-soft', '#f7fafc')
  document.documentElement.style.setProperty('--brand-ink', '#2d3748')
})
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-gray-900" style="--brand: #1a365d; --brand-dark: #0f2040; --brand-soft: #f7fafc; --brand-ink: #2d3748;">
    <header class="sticky top-0 z-50 border-b border-gray-200 bg-white/95 backdrop-blur-sm">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Main Navigation">
        <a href="#main" class="sr-only">Skip to content</a>
        <div class="text-xl font-bold text-(--brand)">{{ b?.title || 'Legal Services' }}</div>
        
        <div class="hidden md:flex gap-6 items-center">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-gray-600 hover:text-(--brand)">{{ link.name }}</a>
          <a href="#contact" class="bg-(--brand) text-white px-4 py-2 rounded-md hover:bg-(--brand-dark)">Contact</a>
        </div>
        
        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Menu" :aria-expanded="isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main id="main">
      <section class="py-20 px-4 bg-(--brand-soft)">
        <div class="mx-auto max-w-4xl text-center">
          <h1 class="text-5xl font-extrabold text-(--brand) mb-6">{{ b?.title }}</h1>
          <p class="text-xl text-gray-600 mb-8">{{ b?.category || 'Professional Legal Association' }} in {{ b?.complete_address?.city || 'Lahore' }}</p>
          <div class="flex gap-4 justify-center">
            <a href="#contact" class="bg-(--brand) text-white px-8 py-3 rounded-md text-lg">Send Enquiry</a>
            <a :href="`tel:${b?.phone}`" class="border border-(--brand) text-(--brand) px-8 py-3 rounded-md text-lg">{{ b?.phone }}</a>
          </div>
        </div>
      </section>

      <section id="about" class="py-20 px-4 max-w-7xl mx-auto">
        <h2 class="text-3xl font-bold mb-8">About Our Practice</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <p class="text-lg text-gray-700 leading-relaxed">
            Located at {{ b?.complete_address?.street }}, we provide dedicated legal support and professional association services. 
            We are committed to maintaining the highest standards of professional conduct and delivering expert assistance to our clients.
          </p>
          <div class="bg-(--brand-soft) p-6 rounded-xl">
            <h3 class="font-bold mb-4">Accessibility</h3>
            <ul class="space-y-2">
              <li v-for="attr in b?.about?.[0]?.options" :key="attr.name" class="flex items-center gap-2">
                <UIcon name="i-lucide-check-circle-2" class="text-(--brand)" />
                {{ attr.name }}
              </li>
            </ul>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20 px-4 bg-gray-50">
        <div class="max-w-7xl mx-auto">
          <h2 class="text-3xl font-bold mb-8">Selected Reviews</h2>
          <div class="grid md:grid-cols-3 gap-6">
            <div v-for="review in reviews.slice(0, 6)" :key="review.review_id" class="bg-white p-6 rounded-lg shadow-sm">
              <div class="flex items-center gap-2 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="sm" />
                <span class="font-semibold">{{ review.Name }}</span>
              </div>
              <p class="text-gray-600 line-clamp-4">{{ review.text_original || review.Description }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 px-4 max-w-7xl mx-auto">
        <h2 class="text-3xl font-bold mb-8">Contact Us</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <p class="mb-6 text-gray-700">Feel free to reach out using the form or the details below. We are here to assist with your legal enquiries.</p>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.address }}</p>
            </div>
          </div>
          
          <form @submit.prevent="submitEmail" class="space-y-4">
            <input type="text" name="website" tabindex="-1" class="hidden" autocomplete="off" aria-hidden="true" v-model="contactForm.website">
            <label class="block">Name <input v-model="contactForm.name" required class="w-full border p-2 rounded" name="name" autocomplete="name"></label>
            <label class="block">Email <input v-model="contactForm.email" type="email" required class="w-full border p-2 rounded" name="email" autocomplete="email"></label>
            <label class="block">Message <textarea v-model="contactForm.message" required class="w-full border p-2 rounded h-32" name="message"></textarea></label>
            <button type="submit" class="w-full bg-(--brand) text-white py-3 rounded-md hover:bg-(--brand-dark)">Send Enquiry via Email</button>
            <p class="text-sm text-gray-500">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="border-t py-12 px-4 bg-gray-100">
      <div class="max-w-7xl mx-auto text-center text-gray-600">
        <p class="font-bold text-gray-900 mb-2">{{ b?.title }}</p>
        <p>&copy; {{ new Date().getFullYear() }} Legal Services Practice. All rights reserved.</p>
      </div>
    </footer>

    <div v-if="isMobileMenuOpen" class="fixed inset-0 z-40 bg-white p-6 md:hidden">
      <button @click="isMobileMenuOpen = false" class="absolute top-4 right-4"><UIcon name="i-lucide-x" class="size-8" /></button>
      <div class="flex flex-col gap-6 mt-12 text-2xl">
        <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMobileMenuOpen = false" class="text-(--brand)">{{ link.name }}</a>
      </div>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
