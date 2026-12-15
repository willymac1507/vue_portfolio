<script lang="ts" setup>
import rings from '@/assets/design/pattern-rings.svg'
import HomeView from '@/views/HomeView.vue'
</script>

<template>
  <div class="w-screen relative px-4 overflow-y-auto overflow-x-hidden">
    <img :src="rings" alt="rings" class="absolute top-31 right-46.75" />
    <div class="w-32.25 h-32.25 rounded-full border border-light-gray absolute top-63.5 left-80" />
    <HomeView />
  </div>
</template>
