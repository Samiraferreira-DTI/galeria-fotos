<script setup>
const props = defineProps({
modelValue: {
  type: String,
  default: "",
},
});

const emit = defineEmits(["update:modelValue"]);

const onInput = (event) => {
emit("update:modelValue", event.target.value);
};
</script>

<template>
<section class="search-section">
  <div class="search-bar">
    <input
      :value="modelValue"
      @input="onInput"
      type="text"
      placeholder="Busque por nome da foto..."
    />
    <button class="search-button" type="button">
      🔍
    </button>
  </div>
</section>
</template>

<style scoped lang="scss">
@import './SearchBar.scss';
</style>