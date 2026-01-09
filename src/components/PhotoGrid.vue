<script setup>
const props = defineProps({
photos: {
  type: Array,
  default: () => [],
},
});
</script>

<template>
<section class="gallery">
  <p v-if="photos.length === 0" class="no-results">
    Nenhuma foto encontrada.
  </p>

  <div v-else class="photos-grid">
    <article
      v-for="photo in photos"
      :key="photo.id"
      class="photo-card"
    >
      <div class="photo-wrapper">
        <img :src="photo.url" :alt="photo.title" />
      </div>
      <h2 class="photo-title">{{ photo.title }}</h2>
    </article>
  </div>
</section>
</template>

<style scoped lang="scss">
@import './PhotoGrid.scss';
</style>