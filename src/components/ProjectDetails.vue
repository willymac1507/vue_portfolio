<script lang="ts" setup>
import PortfolioLink from '@/components/PortfolioLink.vue'

interface Props {
  imageSrc: string
  projectTitle: string
  skills: string[]
  projectUrl: string
  repoUrl: string
}

defineProps<Props>()
</script>

<template>
  <img :alt="imageSrc" :src="imageSrc" class="w-full shadow-md shadow-light-gray rounded-lg" />
  <div class="pt-5 pb-10 w-full flex flex-col justify-between">
    <h2 class="heading-md uppercase">{{ projectTitle }}</h2>
    <div class="flex justify-start gap-4 body-lg text-light-gray pt-1.75 pb-5 flex-wrap">
      <p v-for="skill in skills" :key="skill">{{ skill }}</p>
    </div>
    <div class="flex align-left gap-7.5">
      <PortfolioLink :href="projectUrl" text="view project" />
      <PortfolioLink :href="repoUrl" text="view code" />
    </div>
  </div>
</template>
