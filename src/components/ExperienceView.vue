<script setup>
import { inject } from 'vue'

const projectExperience = inject('projectExperience')
</script>
<template>
  <div class="flex flex-col justify-center items-start gap-6 w-full">
    <div class="flex justify-start w-full items-center">
      <TitleButton class="gap-2.5 py-1 px-3 lg:px-4">
        <p class="title-button-mobile lg:title-button-desktop text-title-text">تجربیات من</p>
      </TitleButton>
    </div>
    <div
      class="flex flex-col justify-start items-center w-full gap-6 lg:border border-main-border lg:p-6 lg:rounded-xl"
    >
      <div
        v-for="project in projectExperience"
        :key="project.id"
        class="flex justify-center items-start gap-4 w-full"
      >
        <!-- //// company logo  -->
        <div
          class="size-11 shrink-0 flex justify-center items-center rounded-[6px] p-[9.43px] border border-main-border"
        >
          <img :src="project.acf?.company_logo" alt="logo" />
        </div>

        <!-- //// company info  -->
        <div class="flex flex-col justify-start items-center gap-4">
          <div class="flex flex-col justify-center items-start gap-2 w-full">
            <div class="flex justify-between items-center w-full">
              <p class="desktop-text2 text-title-text">{{ project.acf.project_name }}</p>
              <div
                class="flex justify-center items-center gap-2.5 rounded-full border border-main-border px-4 py-1 title-button-mobile font-normal text-orange-main"
              >
                <p>{{ project.acf.job_type }}</p>
              </div>
            </div>

            <div class="flex justify-start items-center gap-3.5 text-gray-subtitle mobile-text">
              <p>
                {{ project.acf.job_title }}
              </p>
              <div class="border border-main-border h-3"></div>
              <p>
                {{ project.acf.job_duration }}
              </p>
            </div>
          </div>
          <ul class="list-disc pr-5 space-y-2">
            <li
              v-for="(item, index) in project.acf.job_description
                .split('\n')
                .filter((item) => item.trim())"
              :key="index"
              class="whitespace-pre-line text-gray-subtitle mobile-text lg:desktop-text"
              v-html="item"
            ></li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</template>
