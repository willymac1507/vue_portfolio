<script lang="ts" setup>
import ExperienceItem from './ExperienceItem.vue'

interface Experience {
  title: string
  years: number
}
const experience: Experience[] = [
  { title: 'JavaScript', years: 5 },
  { title: 'TypeScript', years: 2 },
  { title: 'Vue', years: 5 },
  { title: 'Laravel', years: 5 },
  { title: 'PHP', years: 5 },
  { title: 'Tailwind CSS', years: 5 },
  { title: 'Inertia', years: 4 },
  { title: 'Git', years: 5 },
  { title: 'MySql', years: 5 },
]
</script>

<template>
  <div class="pb-20">
    <div class="py-10 w-full flex flex-col gap-6 border-y border-y-white">
      <ExperienceItem
        v-for="item in experience"
        :key="item.title"
        :title="item.title"
        :years="item.years"
      />
    </div>
  </div>
</template>
