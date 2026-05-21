<script setup lang="ts">
import '../../assets/css/internationalStudent.css'

</script>

<template>
  <section
    class="intl"
    aria-labelledby="international-heading"
  >
    <div class="intl__container">

      <img
        src="/collage.png"
        alt="Collage of students and teachers collaborating online"
        class="intl__image"
        loading="lazy"
      />

      <div class="intl__content">

        <h2
          id="international-heading"
          class="intl__title"
        >
          Meet

          <span class="intl__highlight">
            international

            <img
              src="/vect2.png"
              alt=""
              class="intl__underline"
              aria-hidden="true"
            />
          </span>

          students & teachers
        </h2>

        <p class="intl__description">
          Connect with a global community of educators and learners.
          Build lasting relationships and expand your teaching
          horizons across borders.
        </p>

        <a
          href="#"
          class="intl__link"
          aria-label="Explore teachers and students"
        >
          Explore teachers and students →
        </a>

      </div>

    </div>
  </section>
</template>