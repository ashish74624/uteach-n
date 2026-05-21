<script setup lang="ts">
import { ref } from 'vue'
import '../../assets/css/testimonials.css'
import TestimonialCard from './TestimonialCard.vue'

import {
  Io5ArrowBackCircleOutline,
  Io5ArrowForwardCircleOutline,
} from 'vue-icons-plus/io5'

interface TestimonialItem {
  text: string
  author: string
  role: string
  img: string
}

const scrollRef = ref<HTMLElement | null>(null)

const scroll = (direction: 'left' | 'right') => {
  scrollRef.value?.scrollBy({
    left: direction === 'left' ? -200 : 200,
    behavior: 'smooth',
  })
}

const tests: TestimonialItem[] = [
  {
    text: 'Lorem ipsum dolor sit amet consectetur adipisicing elit.. Lorem ipsum dolor sit, amet consectetur adipisicing elit. Nesciunt dignissimos autem, repellendus ut provident aut similique ipsa eius quo est?.',
    author: 'Sarah Johnson',
    role: 'Math Teacher',
    img: '/tsp1.jpg',
  },
  {
    text: 'Lorem ipsum dolor sit amet consectetur adipisicing elit... Lorem ipsum dolor sit, amet consectetur adipisicing elit. Nesciunt dignissimos autem, repellendus ut provident aut similique ipsa eius quo est?',
    author: 'Michael Chen',
    role: 'Physics Educator',
    img: '/tsp2.jpg',
  },
  {
    text: 'Lorem ipsum dolor sit amet consectetur adipisicing elit... Lorem ipsum dolor sit, amet consectetur adipisicing elit. Nesciunt dignissimos autem, repellendus ut provident aut similique ipsa eius quo est?',
    author: 'Emma Williams',
    role: 'English Professor',
    img: '/tsp3.jpg',
  },
  {
    text: 'Lorem ipsum dolor sit amet consectetur adipisicing elit... Lorem ipsum dolor sit, amet consectetur adipisicing elit. Nesciunt dignissimos autem, repellendus ut provident aut similique ipsa eius quo est?',
    author: 'Ashish Kumar',
    role: 'SE Trainee',
    img: '/tsp4.jpg',
  },
  {
    text: 'Lorem ipsum dolor sit amet consectetur adipisicing elit... Lorem ipsum dolor sit, amet consectetur adipisicing elit. Nesciunt dignissimos autem, repellendus ut provident aut similique ipsa eius quo est?',
    author: 'John Doe',
    role: 'Manager',
    img: 'https://picsum.photos/200/300/?blur=2',
  },
]
</script>

<template>
  <section
    class="testimonial"
    aria-labelledby="testimonial-heading"
  >
    <div class="testimonial__container">

      <div class="testimonial__header">

        <h2
          id="testimonial-heading"
          class="testimonial__title"
        >
          What everyone says
        </h2>

        <div
          class="testimonial__controls"
          aria-label="Testimonial navigation controls"
        >

          <button
            type="button"
            aria-label="Scroll testimonials left"
            class="nav__btn"
            @click="scroll('left')"
          >
            <Io5ArrowBackCircleOutline
              class="testimonial__icon"
              aria-hidden="true"
            />
          </button>

          <button
            type="button"
             class="nav__btn"
            aria-label="Scroll testimonials right"
            @click="scroll('right')"
          >
            <Io5ArrowForwardCircleOutline
              class="testimonial__icon"
              aria-hidden="true"
            />
          </button>

        </div>
      </div>

      <div
        ref="scrollRef"
        class="testimonial__scroll"
        tabindex="0"
        aria-label="Testimonials list"
      >

        <TestimonialCard
          v-for="(testimonial, index) in tests"
          :key="index"
          :text="testimonial.text"
          :role="testimonial.role"
          :image="testimonial.img"
          :name="testimonial.author"
        />

      </div>

    </div>
  </section>
</template>