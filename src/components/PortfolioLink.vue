<script lang="ts" setup>
interface Props {
  text: string
  href: string
}

defineProps<Props>()
</script>

<template>
  <a
    :href="href"
    class="uppercase cursor-pointer text-center font-bold text-[16px] leading-6.5 tracking-[2.5px] border-b-2 border-b-primary pb-2.5"
    target="_blank"
  >
    {{ text }}
  </a>
</template>
