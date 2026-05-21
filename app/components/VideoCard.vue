<script setup lang="ts">
import '../../assets/css/video.css'
</script>

<template>
  <section
    class="video-card"
    aria-label="Video preview card"
  >

    <div class="video-card__header">

      <div
        class="video-card__dots"
        aria-hidden="true"
      >
        <span class="dot dot--red"></span>
        <span class="dot dot--yellow"></span>
        <span class="dot dot--green"></span>
      </div>

    </div>

    <div class="video-card__media">
      <img
        src="/vld.jpg"
        alt="Preview of an online learning video"
        class="video-card__image"
        loading="lazy"
      />
    </div>

  </section>
</template>