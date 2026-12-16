<script lang="ts" setup>
import PortfolioLink from '@/components/PortfolioLink.vue'
import weatherApp from '@/assets/images/weatherApp.jpg'
import ProjectDetails from './ProjectDetails.vue'
</script>

<template>
  <div class="w-full flex justify-between items-center pb-10">
    <div class="text-[40px] font-bold leading-10 tracking-[-1.14px]">Projects</div>
    <div class="ml-auto">
      <PortfolioLink href="mailto:william.mccloy@googlemail.com" text="contact me" />
    </div>
  </div>
  <ProjectDetails
    :imageSrc="weatherApp"
    :skills="['Vue', 'Typescript', 'CSS', 'API', 'Responsive']"
    projectTitle="weather app"
    projectUrl="https://weather-now-lake-five.vercel.app/"
    repoUrl="https://github.com/willymac1507/weather-now"
  />
</template>
