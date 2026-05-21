<script setup lang="ts">
import '../../assets/css/features.css'

</script>

<template>
  <section
    class="features"
    aria-labelledby="features-heading"
  >
    <div class="features__inner">

      <div class="features__grid">

        <div class="features__copy">

          <h2
            id="features-heading"
            class="features__title"
          >
            All the cool

            <span class="features__title-highlight">
              features

              <img
                src="/vect1.png"
                alt=""
                class="features__title-underline"
                aria-hidden="true"
              />
            </span>
          </h2>

          <p class="features__body">
            Lorem ipsum dolor sit amet consectetur adipisicing elit.
            Cum asperiores nobis inventore unde fugit cupiditate eaque
            sit tempore optio id aliquam autem eos quod officiis totam
            culpa dicta accusamus sunt, blanditiis delectus animi,
            nemo placeat. Possimus placeat asperiores dolor impedit
            deleniti cupiditate illo voluptates, deserunt delectus
            exercitationem ut quas eum?
          </p>

          <a
            href="#"
            class="features__link"
            aria-label="Explore teachers and students"
          >
            Explore teachers and students →
          </a>

        </div>

        <div class="features__visual">

          <img
            class="features__blob"
            alt=""
            src="/blob4.png"
            aria-hidden="true"
          />

          <div class="features__cards">

            <div class="features__row">

              <article
                class="features__lesson-card"
                aria-label="Popular lesson"
              >

                <div>
                  <span class="features__tag">
                    Popular
                  </span>
                </div>

                <h3 class="features__lesson-title">
                  Design for how people think
                </h3>

                <p class="features__lesson-body">
                  Lorem ipsum dolor sit amet consectetur adipisicing elit
                  cum asperiores nobis
                </p>

                <button
                  type="button"
                  class="features__lesson-btn"
                  aria-label="Take lesson on design for how people think"
                >
                  Take Lesson
                </button>

              </article>

              <div
                class="features__avatars"
                aria-label="Featured instructors"
              >

                <img
                  class="features__avatar-rect"
                  alt="Instructor profile"
                  src="/f3.png"
                  loading="lazy"
                />

                <img
                  class="features__avatar-circle"
                  alt="Instructor profile"
                  src="/f4.png"
                  loading="lazy"
                />

              </div>
            </div>

            <div class="features__row features__row--bottom">

              <img
                class="features__photo features__photo--wide"
                src="/f1.png"
                alt="Online learning session"
                loading="lazy"
              />

              <img
                class="features__photo features__photo--narrow"
                src="/f2.png"
                alt="Student participating in class"
                loading="lazy"
              />

            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>