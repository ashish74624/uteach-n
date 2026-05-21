<script setup lang="ts">
import '../../assets/css/cta.css'

</script>

<template>
  <section
    class="cta"
    aria-labelledby="cta-heading"
  >

    <img
      class="cta__bg cta__bg--left"
      alt=""
      src="/bgimg1.png"
      aria-hidden="true"
    />

    <img
      class="cta__bg-mobile"
      alt=""
      src="/mobileimg.png"
      aria-hidden="true"
    />

    <div class="cta__content">

      <h2
        id="cta-heading"
        class="cta__title"
      >
        Join a world of learning
      </h2>

      <p class="cta__desc">
        Malesuada ut aliquam at ac est nisi, interdum etiam dignissim.
        Risus elit et fringilla habitant ut facilisi.
      </p>

      <button
        type="button"
        class="cta__button"
        aria-label="Sign up now"
      >
        Sign up now
      </button>

    </div>

    <img
      class="cta__bg cta__bg--right"
      alt=""
      src="/bgimg2.png"
      aria-hidden="true"
    />

    <img
      class="cta__bg-mobile"
      alt=""
      src="/mobileimg2.png"
      aria-hidden="true"
    />

  </section>
</template>