<script setup>
import { ref, computed } from "vue";
import HeaderBar from "./components/HeaderBar.vue";
import SearchBar from "./components/SearchBar.vue";
import PhotoGrid from "./components/PhotoGrid.vue";
import AppFooter from "./components/AppFooter.vue";

const searchTerm = ref("");

const photos = [
{ id: 1, title: "Montanhas ao pôr do sol", url: "https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=800&q=80" },
{ id: 2, title: "Cidade de londres", url: "https://images.unsplash.com/photo-1505761671935-60b3a7427bad?auto=format&fit=crop&w=800&q=80" },
{ id: 3, title: "Lago azul", url: "https://images.unsplash.com/photo-1501785888041-af3ef285b470?auto=format&fit=crop&w=800&q=80" },
{ id: 4, title: "Praia paradisíaca", url: "https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=800&q=80" },
{ id: 5, title: "Estrada no deserto", url: "https://images.unsplash.com/photo-1469854523086-cc02fe5d8800?auto=format&fit=crop&w=800&q=80" },
{ id: 6, title: "Café e laptop", url: "https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=800&q=80" },
{ id: 7, title: "Trilhas na montanha", url: "https://images.unsplash.com/photo-1551632811-561732d1e306?auto=format&fit=crop&w=800&q=80" },
{ id: 8, title: "Lago tranquilo", url: "https://images.unsplash.com/photo-1439066615861-d1af74d74000?auto=format&fit=crop&w=800&q=80" },
{ id: 9, title: "DJ em ação", url: "https://images.unsplash.com/photo-1496307042754-b4aa456c4a2d?auto=format&fit=crop&w=800&q=80" },
{ id: 10, title: "Céu estrelado", url: "https://images.unsplash.com/photo-1444703686981-a3abbc4d4fe3?auto=format&fit=crop&w=800&q=80" },
];

const filteredPhotos = computed(() => {
const term = searchTerm.value.trim().toLowerCase();
if (!term) return photos;

return photos.filter((photo) =>
  photo.title.toLowerCase().includes(term)
);
});
</script>

<template>
<div class="app">
  <HeaderBar />

  <main class="main">
    <SearchBar v-model="searchTerm" />
    <PhotoGrid :photos="filteredPhotos" />
  </main>

  <AppFooter />
</div>
</template>

<style scoped>
/* Estilos movidos para src/style.css */
</style>