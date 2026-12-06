<script setup lang="ts">
import { personal } from '~/data/portfolio'

useSeoMeta({
  title: 'Full Stack Developer',
  description:
    'Portfolio de Pablo Livingston, Full Stack Developer especializado en React, Vue.js, Nuxt, Next.js, TypeScript, Node.js y Cloudflare, con productos SaaS, marketplaces y e-commerce en producción.',
  ogTitle: 'Pablo Livingston · Full Stack Developer',
  ogDescription:
    'Full Stack Developer especializado en React, Vue.js, Nuxt, Next.js, TypeScript, Node.js y Cloudflare.',
  ogType: 'website',
})

const jsonLd = {
  '@context': 'https://schema.org',
  '@type': 'Person',
  'name': personal.name,
  'jobTitle': 'Full Stack Developer',
  'email': `mailto:${personal.email}`,
  'address': {
    '@type': 'PostalAddress',
    'addressLocality': 'Buenos Aires',
    'addressCountry': 'AR',
  },
  'sameAs': [personal.linkedin, personal.github],
  'knowsAbout': [
    'React',
    'Vue.js',
    'Nuxt',
    'Next.js',
    'TypeScript',
    'Node.js',
    'Cloudflare Workers',
    'D1',
    'R2',
    'SEO',
    'AI Integration',
    'Data Visualization',
    'Accessibility',
  ],
}

useHead({
  script: [
    {
      type: 'application/ld+json',
      innerHTML: JSON.stringify(jsonLd),
      tagPosition: 'head',
    },
  ],
})
</script>

<template>
  <div>
    <HeroSection />
    <ExperienceSection />
    <ProjectsSection />
    <SkillsSection />
    <ContactSection />
  </div>
</template>
