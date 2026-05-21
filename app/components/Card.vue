<script setup lang="ts">
import '../../assets/css/card.css'

interface Props {
  tag?: string
  tagColor?: string
  title?: string
  description?: string
}

withDefaults(defineProps<Props>(), {
  tagColor: 'purple'
})

const emit = defineEmits<{
  (e: 'takeLesson'): void
}>()

const handleTakeLesson = () => {
  emit('takeLesson')
}
</script>

<template>
  <article class="card">

    <div
      v-if="tag"
      class="card__tag-wrapper"
    >
      <span
        :class="`card__tag card__tag--${tagColor}`"
      >
        {{ tag }}
      </span>
    </div>

    <h2
      v-if="title"
      class="card__title"
    >
      {{ title }}
    </h2>

    <p
      v-if="description"
      class="card__description"
    >
      {{ description }}
    </p>

    <button
      type="button"
      class="card__button"
      aria-label="Take lesson"
      @click="handleTakeLesson"
    >
      Take Lesson
    </button>

  </article>
</template>