<script setup lang="ts">
interface IArticleData {
  id: number;
  title: string;
  thumbnail: string;
  description: string;
}

const route = useRoute();

const productId = route.params.id;

const { data: productData } = await useFetch<IArticleData>(
  `https://dummyjson.com/products/${productId}/`
);
</script>

<template>
  <div class="container">
    <main class="article-page">
      <h1 class="font-lg">{{ productData?.title }}</h1>
      <nuxt-img width="1216" height="700" :src="productData?.thumbnail" />
      <p class="article-page__description">
        <span>About</span>
        {{ productData?.description }}
      </p>
    </main>
  </div>
</template>

<style lang="scss">
.article-page {
  display: flex;
  margin: 120px 112px;
  flex-direction: column;
  align-items: center;
  gap: 80px;

  & h1 {
    align-self: flex-start;
  }

  & img {
    object-fit: fill;
    border: 1px solid gray;
  }

  &__description {
    display: flex;
    flex-direction: column;
    align-self: flex-start;
    font-size: 36px;
    max-width: 695px;
    line-height: 1.24;

    & span {
      font-size: 16px;
      margin-bottom: 32px;
    }
  }
}
</style>
