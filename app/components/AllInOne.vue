<script setup lang="ts">
import LessonCards from './LessonCards.vue'
import { Fa6ArrowRightLong } from 'vue-icons-plus/fa6'
import '../../assets/css/allInOne.css'

const features = [
  'Get and organize records of assignments submission',
  'Built-in video calling & screen sharing',
  'AI-powered grading and feedback system'
]
</script>

<template>
  <section
    class="aio"
    aria-labelledby="aio-heading"
  >
    <div class="aio__container">

      <div class="aio__content">

        <h2
          id="aio-heading"
          class="aio__title"
        >
          An

          <span class="aio__highlight">
            all-in-one

            <img
              src="/vect1.png"
              alt=""
              class="aio__underline"
              aria-hidden="true"
            />
          </span>

          app that makes it easier
        </h2>

        <p class="aio_description">
          Lorem ipsum dolor sit amet, consectetur adipisicing elit.
          Eaque possimus harum sapiente! Adipisci, voluptas similique?
          Eum?
        </p>

        <ul class="aio__list">

          <li
            v-for="(feature, index) in features"
            :key="index"
            class="aio__list-item"
          >

            <span
              class="aio__check"
              aria-hidden="true"
            >
              ✓
            </span>

            <span>
              {{ feature }}
            </span>

          </li>

        </ul>

        <button
          type="button"
          class="aio__cta"
          aria-label="Find more about the app"
        >
          <span>Find more about the app</span>

          <Fa6ArrowRightLong aria-hidden="true" />
        </button>

      </div>

      <LessonCards />

    </div>
  </section>
</template>