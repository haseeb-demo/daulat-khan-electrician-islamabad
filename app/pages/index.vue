<template>
  <UApp>
    <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-amber-100">
      <!-- Navigation -->
      <nav class="fixed top-0 w-full z-50 bg-white/80 backdrop-blur-md border-b border-slate-100">
        <UContainer class="flex items-center justify-between h-16">
          <div class="flex items-center gap-2">
            <div class="w-8 h-8 bg-amber-500 rounded flex items-center justify-center">
              <UIcon name="i-lucide-zap" class="text-white w-5 h-5" />
            </div>
            <span class="font-bold tracking-tight text-lg">Daulat Khan</span>
          </div>
          <div class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
            <a href="#services" class="hover:text-amber-600 transition-colors">Services</a>
            <a href="#about" class="hover:text-amber-600 transition-colors">Emergency</a>
            <a href="#location" class="hover:text-amber-600 transition-colors">Location</a>
          </div>
          <UButton
            to="tel:+923015945840"
            color="amber"
            variant="solid"
            size="sm"
            icon="i-lucide-phone"
            class="rounded-full shadow-sm"
          >
            Call Now
          </UButton>
        </UContainer>
      </nav>

      <main>
        <!-- Hero Section -->
        <section class="relative h-screen flex items-center pt-16 overflow-hidden">
          <UContainer class="grid lg:grid-cols-2 gap-12 items-center z-10">
            <div class="space-y-8">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-50 text-amber-700 text-xs font-bold uppercase tracking-wider border border-amber-100">
                <span class="relative flex h-2 w-2">
                  <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-amber-400 opacity-75"></span>
                  <span class="relative inline-flex rounded-full h-2 w-2 bg-amber-500"></span>
                </span>
                Available 24/7 in Islamabad
              </div>
              <h1 class="text-5xl lg:text-7xl font-extrabold tracking-tight text-slate-900 leading-[1.1]">
                Expert Electrical <br />
                <span class="text-amber-500 underline decoration-amber-200 underline-offset-8">Solutions</span> for Your Home.
              </h1>
              <p class="text-lg text-slate-600 max-w-lg leading-relaxed">
                Professional electrician services in G-11, G-12, and across Islamabad. From emergency repairs to complete wiring, Daulat Khan ensures your safety and comfort.
              </p>
              <div class="flex flex-wrap gap-4">
                <UButton
                  size="xl"
                  color="slate"
                  variant="solid"
                  to="tel:+923015945840"
                  class="px-8 rounded-full"
                >
                  Request Service
                </UButton>
                <UButton
                  size="xl"
                  color="slate"
                  variant="ghost"
                  icon="i-lucide-map-pin"
                  class="rounded-full"
                >
                  View Location
                </UButton>
              </div>
              <div class="flex items-center gap-6 pt-4 border-t border-slate-100">
                <div class="flex -space-x-2">
                  <div v-for="i in 3" :key="i" class="w-10 h-10 rounded-full border-2 border-white bg-slate-200 flex items-center justify-center text-xs font-bold text-slate-500 italic">
                    User
                  </div>
                </div>
                <div class="text-sm">
                  <div class="flex text-amber-400 mb-0.5">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <p class="text-slate-500">Trusted by local residents</p>
                </div>
              </div>
            </div>
            <div class="relative hidden lg:block">
              <div class="absolute -inset-4 bg-amber-500/10 rounded-[2rem] blur-3xl"></div>
              <div class="relative rounded-[2rem] overflow-hidden border border-slate-200 shadow-2xl">
                <img 
                  src="https://lh3.googleusercontent.com/gps-cs-s/ANWiy9Q_ceq8QkbBTLh6pbze09Pj9EvJ7ewnyb1skDPmD4cHyvCEEyRFuyzs2-v3ndEG9jY1yXMRSaNK4_uvX826A2FYMNzw6scRZJr00FcXLDovnws-D8BqxWMMuCVcUlViMQp3pQ-IwFoh-m4=w1000" 
                  alt="Electrical Work"
                  class="w-full h-[600px] object-cover hover:scale-105 transition-transform duration-700"
                />
              </div>
            </div>
          </UContainer>
        </section>

        <!-- Services Section -->
        <section id="services" class="py-24 bg-slate-50">
          <UContainer>
            <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
              <h2 class="text-3xl font-bold text-slate-900">Comprehensive Electrical Services</h2>
              <p class="text-slate-600">Reliable, efficient, and safe. We handle all types of residential and commercial electrical work with professional precision.</p>
            </div>
            <div class="grid md:grid-cols-3 gap-8">
              <UCard v-for="service in services" :key="service.title" class="group hover:shadow-xl transition-all duration-300 border-none ring-1 ring-slate-200">
                <div class="p-6 space-y-4">
                  <div class="w-12 h-12 rounded-2xl bg-amber-50 flex items-center justify-center group-hover:bg-amber-500 group-hover:text-white transition-colors duration-300">
                    <UIcon :name="service.icon" class="w-6 h-6" />
                  </div>
                  <h3 class="text-xl font-bold text-slate-900">{{ service.title }}</h3>
                  <p class="text-slate-500 text-sm leading-relaxed">{{ service.desc }}</p>
                </div>
              </UCard>
            </div>
          </UContainer>
        </section>

        <!-- Stats/Features -->
        <section class="py-24 border-y border-slate-100">
          <UContainer>
            <div class="grid md:grid-cols-4 gap-12 text-center">
              <div v-for="stat in stats" :key="stat.label" class="space-y-2">
                <div class="text-4xl font-black text-slate-900">{{ stat.value }}</div>
                <div class="text-sm font-bold text-slate-400 uppercase tracking-widest">{{ stat.label }}</div>
              </div>
            </div>
          </UContainer>
        </section>

        <!-- Location & Contact -->
        <section id="location" class="py-24 overflow-hidden">
          <UContainer>
            <div class="bg-slate-900 rounded-[3rem] overflow-hidden grid lg:grid-cols-2 shadow-2xl">
              <div class="p-12 lg:p-20 space-y-8">
                <h2 class="text-4xl font-bold text-white tracking-tight">Visit Our Service Base</h2>
                <div class="space-y-6">
                  <div class="flex gap-4">
                    <div class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="text-amber-500 w-5 h-5" />
                    </div>
                    <div>
                      <h4 class="text-white font-bold mb-1">Address</h4>
                      <p class="text-slate-400 text-sm">Service road, G-11/1 G-12, Islamabad, Pakistan</p>
                    </div>
                  </div>
                  <div class="flex gap-4">
                    <div class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="text-amber-500 w-5 h-5" />
                    </div>
                    <div>
                      <h4 class="text-white font-bold mb-1">Working Hours</h4>
                      <p class="text-slate-400 text-sm">Open 24 Hours · Every Day of the Week</p>
                    </div>
                  </div>
                  <div class="flex gap-4">
                    <div class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone-call" class="text-amber-500 w-5 h-5" />
                    </div>
                    <div>
                      <h4 class="text-white font-bold mb-1">Contact</h4>
                      <p class="text-slate-400 text-sm">+92 301 5945840</p>
                    </div>
                  </div>
                </div>
                <UButton
                  to="https://www.google.com/maps/place/Daulat+Khan+Electrician+Islamabad"
                  color="white"
                  variant="solid"
                  size="xl"
                  class="rounded-full px-8"
                  block
                >
                  Get Directions
                </UButton>
              </div>
              <div class="relative h-[400px] lg:h-auto bg-slate-800">
                <div class="absolute inset-0 opacity-40 bg-[url('https://www.google.com/maps/vt/pb=!1m4!1m3!1i14!2i10243!3i6153!2m3!1e0!2sm!3i613204732!3m8!2sen!3spk!5e1105!12m4!1e68!2m2!1sset!2sRoadmap!4e0!5m1!1e0!23i4111425')] bg-center bg-cover"></div>
                <div class="absolute inset-0 bg-gradient-to-t from-slate-900 via-transparent to-transparent"></div>
              </div>
            </div>
          </UContainer>
        </section>
      </main>

      <footer class="py-12 bg-white border-t border-slate-100">
        <UContainer>
          <div class="flex flex-col md:flex-row items-center justify-between gap-8 text-sm text-slate-400 font-medium">
            <div class="flex items-center gap-2">
              <UIcon name="i-lucide-zap" class="text-amber-500 w-4 h-4" />
              <span>&copy; {{ new Date().getFullYear() }} Daulat Khan Electrician. Islamabad, Pakistan.</span>
            </div>
            <div class="flex gap-8">
              <a href="#" class="hover:text-slate-900 transition-colors">Privacy Policy</a>
              <a href="#" class="hover:text-slate-900 transition-colors">Terms of Service</a>
            </div>
          </div>
        </UContainer>
      </footer>
    </div>
  </UApp>
</template>

<script setup lang="ts">
const services = [
  {
    title: 'Emergency Repairs',
    desc: 'Rapid response for power outages, short circuits, and sparking sockets to keep your home safe.',
    icon: 'i-lucide-flame'
  },
  {
    title: 'Full Home Wiring',
    desc: 'Expert installation of wiring for new constructions or old house renovations with safety standards.',
    icon: 'i-lucide-cable'
  },
  {
    title: 'UPS & Generator',
    desc: 'Reliable installation and maintenance of backup power systems for uninterrupted electricity.',
    icon: 'i-lucide-battery-charging'
  },
  {
    title: 'Appliance Fitting',
    desc: 'Professional mounting and connection of ACs, water heaters, fans, and smart home lighting.',
    icon: 'i-lucide-settings-2'
  },
  {
    title: 'Main DB Work',
    desc: 'Installation and troubleshooting of Distribution Boards, breakers, and voltage stabilizers.',
    icon: 'i-lucide-cpu'
  },
  {
    title: 'Safety Audits',
    desc: 'Thorough inspection of your electrical systems to identify and fix potential fire hazards.',
    icon: 'i-lucide-shield-check'
  }
]

const stats = [
  { value: '24/7', label: 'Availability' },
  { value: '100%', label: 'Safety Record' },
  { value: 'G-11/12', label: 'Focus Area' },
  { value: '5.0', label: 'Service Rating' }
]
</script>

<style>
@import "tailwindcss";
@import "@nuxt/ui";

:root {
  --primary: #f59e0b;
}

html {
  scroll-behavior: smooth;
}
</style>
