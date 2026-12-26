<script setup>
import { inject } from 'vue'

const comments = inject('comments')

console.log(comments.value)
</script>
<template>
  <div class="flex flex-col justify-center items-start gap-6 w-full">
    <div class="flex justify-start w-full items-center">
      <TitleButton class="gap-2.5 py-1 px-3 lg:px-4">
        <p class="title-button-mobile lg:title-button-desktop text-title-text">نظرها</p>
      </TitleButton>
    </div>
    <div
      class="flex justify-center items-center gap-2.5 border border-main-border p-8 lg:p-0 lg:w-[612px] lg:h-[472px] rounded-xl"
    ></div>
  </div>
</template>
