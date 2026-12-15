<script lang="ts" setup>
import IconFrontend from '@/components/icons/IconFrontend.vue'
import IconGithub from '@/components/icons/IconGithub.vue'
import IconLinkedin from '@/components/icons/IconLinkedin.vue'
import headshot from '@/assets/images/headshot.png'
</script>

<template>
  <div class="w-full flex justify-around max-h-95.75 relative">
    <img :src="headshot" alt="headshot" class="mx-auto" width="174" />
  </div>
  <div class="pt-5 w-full absolute inset-0 max-h-95.75">
    <div class="heading-md text-white w-full text-center mb-6">willymac1507</div>
    <div class="flex justify-around gap-8">
      <IconGithub class="ml-auto" />
      <IconFrontend />
      <IconLinkedin class="mr-auto" />
    </div>
  </div>
</template>
