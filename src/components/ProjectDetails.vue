<script lang="ts" setup>
import PortfolioLink from '@/components/PortfolioLink.vue'
import type { Project } from '@/types'
import { computed } from 'vue'
import { useMediaQuery } from '@vueuse/core'

interface Props {
  project: Project
}

const props = defineProps<Props>()

const isMobile = useMediaQuery('(max-width: 767px)')
const image = computed(() =>
  isMobile.value ? props.project.mobileImageUrl : props.project.desktopImageUrl,
)
</script>

<template>
  <div class="w-full border border-light-gray rounded-lg max-h-100 md:max-h-200 overflow-x-auto">
    <img :alt="image" :src="image" />
  </div>
  <div class="pt-5 pb-10 w-full flex flex-col justify-between">
    <h2 class="heading-md uppercase">{{ project.title }}</h2>
    <div class="flex justify-start gap-4 body-lg text-light-gray pt-1.75 pb-5 flex-wrap">
      <p v-for="skill in project.skills" :key="skill">{{ skill }}</p>
    </div>
    <div class="flex align-left gap-7.5">
      <PortfolioLink :href="project.projectUrl" text="view project" />
      <PortfolioLink :href="project.repoUrl" text="view code" />
    </div>
  </div>
</template>
