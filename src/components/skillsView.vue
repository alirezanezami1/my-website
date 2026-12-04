<script setup>
import JavaScriptIcon from '@/assets/images/skills/29002857-9e802f08-7ab4-11e7-9c31-604b5d0d0c19 1 (14).png'
import vueIcon from '@/assets/images/skills/vue 1 (2).png'
import NuxtIcon from '@/assets/images/skills/29002857-9e802f08-7ab4-11e7-9c31-604b5d0d0c19 1 (12).png'
import TypeScriptIcon from '@/assets/images/skills/29002857-9e802f08-7ab4-11e7-9c31-604b5d0d0c19 1 (13).png'
import TailwindIcon from '@/assets/images/skills/29002857-9e802f08-7ab4-11e7-9c31-604b5d0d0c19 1 (17).png'
import PiniaIcon from '@/assets/images/skills/29002857-9e802f08-7ab4-11e7-9c31-604b5d0d0c19 1 (11).png'
import VuexIcon from '@/assets/images/skills/29002857-9e802f08-7ab4-11e7-9c31-604b5d0d0c19 1 (16).png'
import AlpineIcon from '@/assets/images/skills/29002857-9e802f08-7ab4-11e7-9c31-604b5d0d0c19 1 (18).png'
import VueUseIcon from '@/assets/images/skills/29002857-9e802f08-7ab4-11e7-9c31-604b5d0d0c19 1 (15).png'
import BootstrapIcon from '@/assets/images/skills/29002857-9e802f08-7ab4-11e7-9c31-604b5d0d0c19 1 (10).png'

const skills = [
  { title: 'JavaScript', url: JavaScriptIcon },
  { title: 'Vue.Js', url: vueIcon },
  { title: 'Nuxt.js', url: NuxtIcon },
  { title: 'TypeScript', url: TypeScriptIcon },
  { title: 'Alpine.js', url: AlpineIcon },
  { title: 'Tailwind', url: TailwindIcon },
  { title: 'Pinia', url: PiniaIcon },
  { title: 'Vuex', url: VuexIcon },
  { title: 'VueUse', url: VueUseIcon },
  { title: 'Bootstrap', url: BootstrapIcon },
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
    >
      <p class="text-title-text desktop-text2 lg:text-lg">مهارت های من چیه ؟</p>
      <div
        class="flex flex-wrap justify-start lg:justify-center items-center gap-3 lg:gap-6 w-full"
      >
        <div
          v-for="skill in skills"
          :key="skill.title"
          class="relative group flex justify-center items-center gap-2 rounded-lg border border-main-border hover:border-orange-main py-1 px-3 lg:p-3 lg:cursor-pointer"
        >
          <img :src="skill.url" alt="logo" class="size-7 lg:size-10" />
          <p class="text-title-text mobile-text lg:hidden">{{ skill.title }}</p>

          <div
            class="hidden group-hover:lg:flex justify-center items-center border border-main-border absolute -top-10 bg-second-white px-4 rounded-full"
          >
            <p class="text-title-text desktop-text2">{{ skill.title }}</p>
            <svg
              class="absolute -bottom-2.5"
              xmlns="http://www.w3.org/2000/svg"
              width="16"
              height="9"
              viewBox="0 0 16 9"
              fill="none"
            >
              <path
                d="M4.6718 7.0077C6.25509 9.38263 9.74491 9.38263 11.3282 7.0077L16 0H0L4.6718 7.0077Z"
                fill="#E4E4E4"
              />
            </svg>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
