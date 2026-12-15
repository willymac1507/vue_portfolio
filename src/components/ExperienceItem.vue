<script lang="ts" setup>
interface Props {
  title: string
  years: number
}
defineProps<Props>()
</script>

<template>
  <div class="flex flex-col items-center">
    <p class="text-[2rem] leading-10 font-bold tracking-[-1px]">{{ title }}</p>
    <p class="text-[1rem] leading-6.5 font-medium text-light-gray">{{ years }} Years Experience</p>
  </div>
</template>
