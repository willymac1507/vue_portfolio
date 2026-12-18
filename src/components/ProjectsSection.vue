<script lang="ts" setup>
import PortfolioLink from '@/components/PortfolioLink.vue'
import ProjectDetails from './ProjectDetails.vue'
import type { Project } from '@/types'
import type { ComputedRef } from 'vue'
import { computed, ref, watch } from 'vue'
import { useMediaQuery } from '@vueuse/core'
import feedbackAppMobile from '@/assets/images/feedbackAppMobile.png'
import feedbackAppDesktop from '@/assets/images/feedbackAppDesktop.png'
import weatherAppMobile from '@/assets/images/weatherAppMobile.png'
import weatherAppDesktop from '@/assets/images/weatherAppDesktop.jpg'

const isMobile = useMediaQuery('(max-width: 767px)')
const weatherApp = ref('')
const feedbackApp = ref('')

watch(
  isMobile,
  async (mobile) => {
    const weatherAppImage = mobile
      ? await import('@/assets/images/weatherAppMobile.png')
      : await import('@/assets/images/weatherAppDesktop.jpg')
    const feedbackAppImage = mobile
      ? await import('@/assets/images/feedbackAppMobile.png')
      : await import('@/assets/images/feedbackAppDesktop.png')
    weatherApp.value = weatherAppImage.default
    feedbackApp.value = feedbackAppImage.default
  },
  { immediate: true },
)

const projects: ComputedRef<Project[]> = computed(() => {
  return [
    {
      mobileImageUrl: weatherAppMobile,
      desktopImageUrl: weatherAppDesktop,
      title: 'weather app',
      projectUrl: 'https://weather-now-lake-five.vercel.app/',
      repoUrl: 'https://github.com/willymac1507/weather-now',
      skills: ['Vue', 'Typescript', 'CSS', 'API', 'Responsive'],
    },
    {
      mobileImageUrl: feedbackAppMobile,
      desktopImageUrl: feedbackAppDesktop,
      title: 'feedback app',
      projectUrl: 'https://feedback.camelcase.uk/dashboard',
      repoUrl: 'https://github.com/willymac1507/fem_feedback',
      skills: ['Vue', 'Laravel', 'Inertia', 'Typescript', 'MySql', 'CSS', 'Responsive'],
    },
  ]
})
</script>

<template>
  <div class="w-full flex justify-between items-center pb-10">
    <div class="text-[40px] font-bold leading-10 tracking-[-1.14px]">Projects</div>
    <div class="ml-auto">
      <PortfolioLink href="mailto:william.mccloy@googlemail.com" text="contact me" />
    </div>
  </div>
  <ProjectDetails v-for="project in projects" :key="project.title" :project="project" />
</template>
