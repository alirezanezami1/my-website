<script setup>
const skills = [
  {title: 'Vue.Js', url: ''},
  {title: 'Alpine.Js', url: ''},
]
</script>

<template>
  <div class="flex flex-col justify-center items-start gap-4 lg:gap-6 w-full">
    <div class="flex justify-start w-full items-center">
      <TitleButton class="gap-2.5 py-1 px-3 lg:px-4">
        <p class="title-button-mobile lg:title-button-desktop text-title-text">مهارت ها</p>
      </TitleButton>
    </div>

    <div
      class="flex flex-col justify-center items-start gap-[17px] lg:gap-[58px] w-full border border-gray-bg p-4 lg:p-6 rounded-xl"
    ></div>
  </div>
</template>
