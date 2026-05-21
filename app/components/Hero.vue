<script setup lang="ts">
import { CgPlayButtonO } from 'vue-icons-plus/cg'
import '../../assets/css/hero.css'

const companyLogos = Array.from({ length: 5 }, (_, i) => ({
  id: i + 1,
  src: `/c${i + 1}.png`,
  alt: `Trusted company ${i + 1}`
}))
</script>

<template>
  <section class="hero" aria-labelledby="hero-heading">
    <div class="hero-container">

      <div class="hero-content">

        <div class="hero-text">

          <h1 id="hero-heading" class="hero-title">
            <span class="highlight">
              Teach

              <img
                src="/vect1.png"
                alt=""
                class="highlight-underline"
                aria-hidden="true"
              />
            </span>

            students worldwide
          </h1>

          <p class="hero-description">
            Give your student the complete freedom to learning at their own
            space. Teach what you have to teach with our completely
            customizable and flexible platform.
          </p>

        </div>

        <div class="hero-actions">

          <button
            type="button"
            class="btn-primary"
            aria-label="Sign up for free"
          >
            Sign Up Free
          </button>

          <button
            type="button"
            class="btn-secondary"
            aria-label="Watch product demo"
          >
            <CgPlayButtonO
              class="icon"
              aria-hidden="true"
            />

            <span>View Demo</span>
          </button>

        </div>

        <div
          class="hero-trust"
          aria-label="Trusted by leading companies"
        >
          <p class="trust-text">
            Trusted by leading companies
          </p>

          <div class="trust-logos">

            <img
              v-for="company in companyLogos"
              :key="company.id"
              :src="company.src"
              :alt="company.alt"
              class="trust-logo"
              loading="lazy"
            />

          </div>
        </div>

      </div>

      <div class="hero-image">
        <img
          src="/grp50.png"
          alt="Illustration of a student learning online"
          loading="eager"
        />
      </div>

    </div>
  </section>
</template>