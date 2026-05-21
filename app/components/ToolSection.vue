<script setup lang="ts">
import BrowserTab from './BrowserTab.vue'
import '../../assets/css/tool-section.css'

const items = [
  'classRoom',
  'drive',
  'google',
  'camera',
  'infinite',
  'calender',
  'up',
  'wifi',
  'game'
]

const toolIcons = items.map((item, index) => ({
  id: index,
  src: `/${item}.png`,
  alt: `${item} tool icon`
}))
</script>

<template>
  <section
    class="tool-section"
    aria-labelledby="tools-heading"
  >
    <div class="tool-section__container">

      <div class="tool-section__bg">

        <div
          class="tool-section__blobs"
          aria-hidden="true"
        >
          <img
            src="/blob1.png"
            alt=""
            class="tool-section__blob tool-section__blob--1"
          />

          <img
            src="/blob2.png"
            alt=""
            class="tool-section__blob tool-section__blob--2"
          />
        </div>

      </div>

      <div class="tool-section__content">

        <div class="tool-section__header">

          <h2
            id="tools-heading"
            class="tool-section__title"
          >
            All the

            <span class="tool-section__title-highlight">
              tools

              <img
                src="/vect1.png"
                alt=""
                class="tool-section__underline"
                aria-hidden="true"
              />
            </span>

            that you need
          </h2>

          <p class="tool-section__description">
            All tools are in one integrated package to teach and manage your
            courses with complete control over all aspects of the learning
            experience
          </p>

        </div>

        <BrowserTab />

      </div>
    </div>

    <div class="tool-section__icons-wrapper">

      <div
        class="tool-section__icons"
        aria-label="Available teaching tools"
      >

        <div
          v-for="tool in toolIcons"
          :key="tool.id"
          class="tool-section__icon"
        >
          <img
            :src="tool.src"
            :alt="tool.alt"
            class="tool-section__icon-img"
            loading="lazy"
          />
        </div>

      </div>
    </div>
  </section>
</template>