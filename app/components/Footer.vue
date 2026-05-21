<script setup lang="ts">
import { Fa6ArrowRightLong } from 'vue-icons-plus/fa6'
import '../../assets/css/footer.css'

interface FooterLink {
  t: string
  beta?: boolean
  isLink?: boolean
}

interface FooterSection {
  title: string
  items: FooterLink[]
}

const footerItems: FooterSection[] = [
  {
    title: 'Product',
    items: [
      { t: 'Pricing' },
      { t: 'Overview' },
      { t: 'Browser' },
      { t: 'Accessibility', beta: true },
    ],
  },
  {
    title: 'Solutions',
    items: [
      { t: 'Brainstorming' },
      { t: 'Ideation' },
      { t: 'Wireframing' },
      { t: 'Research' },
    ],
  },
  {
    title: 'Resources',
    items: [
      { t: 'Help Center' },
      { t: 'Blog' },
      { t: 'Tutorials' },
      { t: 'FAQs' },
    ],
  },
  {
    title: 'Support',
    items: [
      { t: 'Contact Us' },
      { t: 'Developers' },
      { t: 'Documentation' },
      { t: 'Integration' },
    ],
  },
  {
    title: 'Company',
    items: [
      { t: 'About' },
      { t: 'Press' },
      { t: 'Events' },
      { t: 'Request Demo', isLink: true },
    ],
  },
]

const bottomLinks = ['Terms', 'Privacy', 'Contact']
</script>

<template>
  <footer class="footer">
    <div class="footer__container">

      <div class="footer__top">

        <div class="footer__logo">
          <img
            src="/logo2.png"
            alt="Teach logo"
          />

          <h2 class="footer__title">teach</h2>
        </div>

        <nav
          v-for="(section, index) in footerItems"
          :key="index"
          class="footer__col"
          :aria-label="section.title"
        >

          <h3 class="footer__heading">
            {{ section.title }}
          </h3>

          <ul class="footer__list">

            <li
              v-for="(item, itemIndex) in section.items"
              :key="itemIndex"
            >

              <a
                href="#"
                class="footer__link"
              >
                {{ item.t }}

                <Fa6ArrowRightLong
                  v-if="item.isLink"
                  class="footer__icon-inline"
                  aria-hidden="true"
                />

                <span
                  v-if="item.beta"
                  class="footer__badge"
                  aria-label="Beta feature"
                >
                  BETA
                </span>

              </a>

            </li>

          </ul>

        </nav>

      </div>

      <div class="footer__bottom">

        <p class="footer__copyright">
          uteach © 2023. All rights reserved.
        </p>

        <div class="footer__bottom-right">

          <nav
            class="footer__links"
            aria-label="Legal and contact links"
          >

            <a
              v-for="label in bottomLinks"
              :key="label"
              href="#"
              class="footer__small-link"
            >
              {{ label }}
            </a>

          </nav>

          <div
            class="footer__actions"
            aria-label="Footer settings"
          >

            <button
              type="button"
              class="footer__action-btn"
              aria-label="Select language"
            >

              <svg
                width="15"
                height="15"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="1.8"
                stroke-linecap="round"
                stroke-linejoin="round"
                aria-hidden="true"
              >
                <circle cx="12" cy="12" r="10" />
                <line x1="2" y1="12" x2="22" y2="12" />
                <path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z" />
              </svg>

              EN

            </button>

            <button
              type="button"
              class="footer__action-btn"
              aria-label="Select currency"
            >

              <svg
                width="14"
                height="14"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
                aria-hidden="true"
              >
                <path d="M4 9a8 8 0 0 1 14.93-4" />
                <path d="M4 15a8 8 0 0 0 14.93 4" />
                <line x1="2" y1="12" x2="15" y2="12" />
                <line x1="2" y1="9" x2="12" y2="9" />
                <line x1="2" y1="15" x2="12" y2="15" />
              </svg>

              EUR

            </button>

            <button
              type="button"
              aria-label="Accessibility options"
              class="footer__icon-btn"
            >

              <svg
                width="18"
                height="18"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="1.8"
                stroke-linecap="round"
                stroke-linejoin="round"
                aria-hidden="true"
              >
                <circle cx="12" cy="12" r="10" />
                <circle cx="12" cy="7" r="1" fill="currentColor" />
                <path d="M9 12h6" />
                <path d="M10 17l2-5 2 5" />
                <path d="M9 12l-1 5" />
                <path d="M15 12l1 5" />
              </svg>

            </button>

          </div>
        </div>
      </div>
    </div>
  </footer>
</template>