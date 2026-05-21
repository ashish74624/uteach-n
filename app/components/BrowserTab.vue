<script setup lang="ts">
import { IoArrowForward, IoArrowBack } from 'vue-icons-plus/io'
import '../../assets/css/browserTab.css'

</script>

<template>
  <section
    class="browser"
    :style="{ aspectRatio: '16/9' }"
    aria-label="Browser preview"
  >

    <div class="browser__bar">

      <div
        class="browser__dots"
        aria-hidden="true"
      >
        <div class="browser__dot browser__dot--red"></div>
        <div class="browser__dot browser__dot--yellow"></div>
        <div class="browser__dot browser__dot--green"></div>
      </div>

      <div class="browser__url-wrap">
        <div
          class="browser__url"
          aria-label="Website URL"
        >
          uteach.com
        </div>
      </div>

      <div
        class="browser__nav"
        aria-label="Browser navigation"
      >

        <button
          type="button"
          class="browser__nav-btn"
          aria-label="Go back"
          :tabindex="-1"
        >
          <IoArrowBack
            class="browser__nav-icon browser__nav-icon--muted"
            aria-hidden="true"
          />
        </button>

        <button
          type="button"
          class="browser__nav-btn"
          aria-label="Go forward"
          :tabindex="-1"
        >
          <IoArrowForward
            class="browser__nav-icon"
            aria-hidden="true"
          />
        </button>

      </div>
    </div>

    <div
      class="browser__viewport"
      aria-hidden="true"
    ></div>

  </section>
</template>