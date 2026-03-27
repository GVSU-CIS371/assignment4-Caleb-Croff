<template>
  <div class="syrup" :style="syrupStyle"></div>
</template>

<script setup lang="ts">
import { computed } from "vue";
import { useBeverageStore } from "../stores/beverageStore";

const beverageStore = useBeverageStore();

const syrupStyle = computed(() => {
  switch (beverageStore.selectedSyrup.name) {
    case "Vanilla":
      return {
        background:
          "repeating-linear-gradient(45deg, #fff 0px, #fff 10px, #e1cf95 10px, #e1cf95 20px)",
      };
    case "Caramel":
      return {
        background:
          "repeating-linear-gradient(45deg, #f0c66b 0px, #f0c66b 10px, #d79a2b 10px, #d79a2b 20px)",
      };
    case "Hazelnut":
      return {
        background:
          "repeating-linear-gradient(45deg, #8d6239 0px, #8d6239 10px, #6b4423 10px, #6b4423 20px)",
      };
    default:
      return { background: "transparent" };
  }
});
</script>
<style lang="scss" scoped>
.syrup {
  transform: translateY(400%);
  background-color: #c6c6c6;
  position: relative;
  width: 100%;
  height: 20%;
  animation: pour-tea 2s 1s forwards;
  z-index: 2;
}
</style>
