<template>
  <div class="baseBeverage" :style="baseStyle"></div>
</template>

<script setup lang="ts">
import { computed } from "vue";
import { useBeverageStore } from "../stores/beverageStore";

const beverageStore = useBeverageStore();

const baseStyle = computed(() => {
  switch (beverageStore.selectedBase.name) {
    case "Green Tea":
      return { background: "linear-gradient(to bottom, #dcefd3 0%, #b7d8a9 100%)" };
    case "Black Tea":
      return { background: "linear-gradient(to bottom, #a05a2c 0%, #6e3814 100%)" };
    default:
      return { background: "linear-gradient(to bottom, #7c5a43 0%, #4f3424 100%)" };
  }
});
</script>

<style scoped>
.baseBeverage {
  position: relative;
  width: 100%;
  height: 100%;
  bottom: 0;
  animation: pour-tea 2s;
  z-index: 300;
  /* // border-radius: 0.05em 0.05em 2.2em 2.2em; */
}
</style>
