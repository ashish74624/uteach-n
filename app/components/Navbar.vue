<script setup lang="ts">
import { ref } from 'vue'
import { Menu, X } from 'lucide-vue-next'
import '../../assets/css/navbas.css'

const isMenuOpen = ref(false)

const menuItems = [
  'Product',
  'Solutions',
  'Pricing',
  'Resources'
]
</script>

<template>
  <nav class="navbar">
    <div class="navbar-container">

      <div class="navbar-left">
        <div class="logo">
          <img
            src="/logo.png"
            alt="Teach logo"
            class="logo-img"
          />
          <span class="logo-text">teach</span>
        </div>

        <ul class="nav-links">
          <li v-for="(item, i) in menuItems" :key="i">
            <a href="#" class="nav-link">
              {{ item }}
            </a>
          </li>
        </ul>
      </div>

      <div class="navbar-right">
        <a href="#" class="login-link">
          Log In
        </a>

        <button class="btn-outline">
          Sign Up Now
        </button>
      </div>

      <button
        class="menu-toggle"
        @click="isMenuOpen = !isMenuOpen"
        aria-label="Toggle menu"
      >
        <Menu v-if="!isMenuOpen" :size="24" />
        <X v-else :size="24" />
      </button>

    </div>

    <div v-if="isMenuOpen" class="mobile-menu">
      <a
        v-for="(item, i) in menuItems"
        :key="i"
        href="#"
        class="mobile-link"
      >
        {{ item }}
      </a>

      <button class="btn-outline full-width">
        Sign In
      </button>
    </div>
  </nav>
</template>