<script setup lang="ts">
const LINKS_LEFT = ["Facebook", "Instagram", "Telegram"];
const LINKS_RIGHT = ["Behance", "Linkedin", "Privacy Policy"];
</script>

<template>
  <div class="app-footer-wrapper">
    <div class="container">
      <footer class="app-footer">
        <div class="app-footer__top">
          <div class="app-footer__top-left">
            <p>Is there a project?</p>
            <p class="font-xxl underline">
              Let’s work <br />
              together
            </p>
          </div>
          <div class="app-footer__top-right">
            <div class="app-footer__location">
              <p>For all questions</p>

              <p>
                +7 (920) 278—00—68 <br />
                qtim@agency.com
              </p>
            </div>

            <div class="app-footer__location">
              <p>Office in Russia</p>

              <div>
                <p>
                  139 Ruben Station Lake <br />
                  Drew, NM 52678
                </p>
                <icons-location class="app-footer__location-icon" />
              </div>
            </div>

            <div class="app-footer__location">
              <p>Office in Dubai</p>
              <div>
                <p>
                  139 Ruben Station Lake <br />
                  Drew, NM 52678
                </p>
                <icons-location class="app-footer__location-icon" />
              </div>
            </div>
          </div>
        </div>

        <div class="app-footer__bottom">
          <div class="app-footer__links-left">
            <nuxt-link
              v-for="link in LINKS_RIGHT"
              class="app-footer__link"
              to="/"
            >
              {{ link }}
            </nuxt-link>
          </div>

          <nuxt-link class="app-footer__link-go" to="/"> Go </nuxt-link>

          <div class="app-footer__bottom-circle"></div>

          <div class="app-footer__links-right">
            <nuxt-link
              v-for="link in LINKS_LEFT"
              class="app-footer__link"
              to="/"
            >
              {{ link }}
            </nuxt-link>
          </div>
        </div>
      </footer>
    </div>
  </div>
</template>

<style lang="scss">
.app-footer-wrapper {
  background-color: var(--color-pink);
}
.app-footer {
  height: 900px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between;
  gap: 200px;
  padding: 0 112px 30px 112px;
  overflow: hidden;

  &__top {
    width: 100%;
    display: flex;
    margin-top: 140px;
    gap: 369px;

    &-left {
      display: flex;
      flex-direction: column;
      padding-bottom: 139px;
      gap: 56px;
    }
    &-right {
      display: flex;
      flex-direction: column;
      margin-top: 75px;
      font-size: 16px;
      gap: 36px;
    }
  }
  &__location {
    display: flex;
    flex-direction: column;
    gap: 12px;

    &-icon {
      margin-top: 8px;
    }
  }

  &__bottom {
    width: 100%;
    position: relative;
    display: grid;
    grid-template-columns: 45% 10% 45%;

    &-circle {
      left: 50%;
      bottom: -30px;
      position: absolute;
      width: 358px;
      height: 358px;
      border-radius: 50%;
      background-color: var(--color-black);
      transform: translate(-50%, 50%);
    }
  }

  &__links-left {
    display: flex;
    align-items: center;
    justify-content: flex-start;
    color: var(--color-black);
    font-size: 16px;
    gap: 32px;
  }
  &__links-right {
    display: flex;
    align-items: center;
    justify-content: flex-end;
    color: var(--color-black);
    font-size: 16px;
    gap: 32px;
  }
  &__link {
    text-decoration: underline;

    &-go {
      display: flex;
      justify-content: center;
      font-size: 32px;
      color: var(--color-white);
      z-index: 1;
    }
  }
}
</style>
