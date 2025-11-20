<script setup lang="ts">
interface IArticleData {
  id: number;
  thumbnail: string;
  description: string;
}

interface DummyResponce<T> {
  limit: number;
  products: T[];
}
const { data } = useFetch<DummyResponce<IArticleData>>(
  "https://dummyjson.com/products/"
);

const pageSize: number = 8;

const currentPage = ref<number>(1);

const hasPreviousPage = computed(() => currentPage.value > 1);
const hasNextPage = computed(() => currentPage.value < totalPages.value);

const totalPages = computed(() =>
  data.value?.products ? Math.ceil(data.value?.products.length / pageSize) : 0
);

const products = computed(() => {
  const startIndex = (currentPage.value - 1) * pageSize;
  const endIndex = startIndex + pageSize;
  return data.value?.products.slice(startIndex, endIndex);
});

const goToPreviousPage = () => {
  if (hasPreviousPage.value) {
    currentPage.value--;
  }
  window.scrollTo(0, 200);
};

const goToNextPage = () => {
  if (hasNextPage.value) {
    currentPage.value++;
  }
  window.scrollTo(0, 200);
};

const goToPage = (page: number) => {
  if (page >= 1 && page <= totalPages.value) {
    currentPage.value = page;
  }
  window.scrollTo(0, 200);
};
</script>

<template>
  <div class="container">
    <main class="articles-page">
      <h1 class="font-lg">Articles</h1>
      <div class="articles-page__list">
        <div
          v-for="item in products"
          :key="item.id"
          class="articles-page__item"
          @click="navigateTo(`/article/${item.id}`)"
        >
          <nuxt-img width="280" height="280" :src="item.thumbnail" />
          <p>{{ item.description }}</p>
          <div class="articles-page__read-more">
            <nuxt-link :to="`/article/${item.id}`"> Read more </nuxt-link>
          </div>
        </div>
      </div>

      <div class="articles-page__pagination">
        <button
          v-if="hasPreviousPage"
          class="articles-page__pagination-button button-arrow"
          @click="goToPreviousPage()"
        >
          <icons-chevron class="chevron-left" />
        </button>
        <button
          v-for="(item, index) in totalPages"
          :key="index"
          :class="[
            'articles-page__pagination-button',
            { button_active: index === currentPage - 1 },
          ]"
          @click="goToPage(index + 1)"
        >
          {{ index + 1 }}
        </button>

        <button
          v-if="hasNextPage"
          class="articles-page__pagination-button button-arrow"
          @click="goToNextPage()"
        >
          <icons-chevron />
        </button>
      </div>
    </main>
  </div>
</template>

<style lang="scss">
.articles-page {
  margin: 120px 112px;

  &__list {
    display: grid;
    gap: 44px 32px;
    margin-top: 59px;
    grid-template-columns: repeat(auto-fill, 280px);
  }

  &__item {
    cursor: pointer;
    transition: transform 0.1s ease-in;

    & img {
      border: 1px solid grey;
    }
    & p {
      height: 72px;
      font-size: 20px;
      margin-top: 24px;
      line-height: 1.2;
      display: -webkit-box;
      -webkit-line-clamp: 3;
      -webkit-box-orient: vertical;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    &:hover {
      transform: translateY(-20px);
    }
  }

  &__pagination {
    display: flex;
    align-items: center;
    gap: 8px;

    &-button {
      width: 44px;
      height: 44px;
      border: none;
      margin-top: 50px;
      border-radius: 12px;
    }
  }
  &__read-more {
    opacity: 0;
    font-size: 20px;
    margin-top: 12px;
    color: var(--color-pink);
    transition: opacity 0.3s ease;
  }

  &__item:hover &__read-more {
    opacity: 1;
  }
}

.button_active {
  border: none;
  border-radius: 12px;
  color: var(--color-white);
  background-color: var(--color-black);
}

.button-arrow {
  background-color: transparent;
  border: 1px solid gray;
}

.chevron-left {
  transform: scale(-1, 1);
}
</style>
