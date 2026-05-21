<script setup lang="ts">
import VideoCard from './VideoCard.vue'
import Card from './Card.vue'
import '../../assets/css/lessonCard.css'

interface Lesson {
  id: number
  tag: string
  tagColor: string
  title: string
  description: string
  accent: string
}

const lessons: Lesson[] = [
  {
    id: 1,
    tag: 'Featured',
    tagColor: 'purple',
    title: 'The map of mathematics',
    description:
      'Egestas elit dui scelerisque ut eu purus aliquam .',
    accent: 'orange',
  },
  {
    id: 2,
    tag: 'Popular',
    tagColor: 'blue',
    title: 'Design for how people think',
    description:
      'Aliquam ut euismod condimentum elementum ultricies.',
    accent: 'blue',
  },
  {
    id: 3,
    tag: 'New',
    tagColor: 'green',
    title: 'International & commercial law',
    description:
      'Molestie integer eu arcu, mauris bibendum rhoncus.',
    accent: 'green',
  },
]

const handleTakeLesson = (lesson: Lesson) => {
  console.log(`Taking lesson: ${lesson.title}`)
}
</script>

<template>
  <section
    class="lesson-cards"
    aria-labelledby="lessons-heading"
  >

    <div
      class="lesson-cards__blob-wrap"
      aria-hidden="true"
    >
      <img
        src="/blob3.png"
        alt=""
        class="lesson-cards__blob"
      />
    </div>

    <div class="lesson-cards__video-wrap">
      <VideoCard />
    </div>

    <div
      class="lesson-cards__cards-row"
      aria-label="Available lessons"
    >

      <Card
        v-for="lesson in lessons"
        :key="lesson.id"
        :tag="lesson.tag"
        :tag-color="lesson.tagColor"
        :title="lesson.title"
        :description="lesson.description"
        @takeLesson="handleTakeLesson(lesson)"
      />

    </div>

  </section>
</template>