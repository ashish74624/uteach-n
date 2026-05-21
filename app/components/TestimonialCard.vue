<script setup lang="ts">
import '../../assets/css/testimonialCard.css'

interface Props {
  text: string
  name: string
  role: string
  image: string
}

defineProps<Props>()
</script>

<template>
  <article
    class="testimonial-card"
    :aria-label="`Testimonial from ${name}`"
  >

    <p class="testimonial-card__text">
      {{ text }}
    </p>

    <footer class="testimonial-card__footer">

      <img
        :src="image"
        :alt="`${name} profile photo`"
        class="testimonial-card__img"
        loading="lazy"
      />

      <div>

        <h3 class="testimonial-card__name">
          {{ name }}
        </h3>

        <p class="testimonial-card__role">
          {{ role }}
        </p>

      </div>

    </footer>

  </article>
</template>