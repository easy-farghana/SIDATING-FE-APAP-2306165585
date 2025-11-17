<template>
  <button class="v-button">
    <slot></slot>
  </button>
</template>

<style scoped>
@reference "@/assets/main.css";

.v-button {
  @apply w-full text-lg font-semibold hover:text-fuchsia-100 py-1 rounded-2xl;
}
</style>
