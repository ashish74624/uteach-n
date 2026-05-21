<script setup lang="ts">
import '../../assets/css/stats.css'

interface StatItem {
  icon: string
  value: string
  description: string
}

const items: StatItem[] = [
  {
    icon: 'heart',
    value: '195',
    description: 'user countries'
  },
  {
    icon: 'diamond',
    value: '1 M',
    description: 'valued teachers'
  },
  {
    icon: 'scholar',
    value: '17 M',
    description: 'happy students'
  }
]
</script>

<template>
  <section
    class="stats"
    aria-label="Platform statistics"
  >
    <div class="stats__container">

      <div class="stats__grid">

        <article
          v-for="(item, index) in items"
          :key="index"
          class="stats__item"
        >

          <img
            class="stats__icon"
            :src="`/${item.icon}.png`"
            :alt="`${item.description} icon`"
            loading="lazy"
          />

          <div
            class="stats__value"
            :aria-label="item.value"
          >
            {{ item.value }}
          </div>

          <p class="stats__label">
            {{ item.description }}
          </p>

        </article>

      </div>

    </div>
  </section>
</template>