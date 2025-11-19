<script setup lang="ts"></script>

<template>
  <div class="container">
    <header class="app-header">
      <nuxt-link class="app-header__logo">
        <nuxt-img src="/images/logo.webp" alt="logo" />
      </nuxt-link>

      <nav class="app-header__navigation">
        <nuxt-link to="/works"> Works </nuxt-link>
        <nuxt-link to="/about"> About </nuxt-link>
      </nav>

      <div class="app-header__profile">
        <div class="app-header__profile-avatar">
          <nuxt-img src="/images/uk.png" alt="avatar" />
        </div>
        <button class="app-header__profile-button">Lets Work</button>
      </div>
    </header>
  </div>
</template>

<style lang="scss">
.app-header {
  display: flex;
  align-items: center;
  padding: 35px 40px;

  &__logo {
    margin-right: auto;
  }
  &__navigation {
    display: flex;
    align-items: center;
    margin-right: 90px;
    font-size: 20px;
    gap: 58px;
  }
  &__profile {
    display: flex;
    align-items: center;
    gap: 16px;

    &-avatar {
      width: 52px;
      height: 52px;
      border: 2px solid #0000001a;
      border-radius: 50%;
      display: grid;
      place-content: center;
    }
    &-button {
      border: none;
      cursor: pointer;
      font-size: 20px;
      padding: 16px 32px;
      border-radius: 30px;
      background-color: var(--color-black);
      color: var(--color-white);
    }
  }
}
</style>
