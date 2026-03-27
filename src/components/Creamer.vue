<template>
  <div class="froth" :style="creamerSurfaceStyle">
    <div v-for="index in 5" :key="index" class="foam" :style="foamStyle"></div>
  </div>
</template>

<script setup lang="ts">
import { computed } from "vue";
import { useBeverageStore } from "../stores/beverageStore";

const mugColor = "#c6c6c6";
const beverageStore = useBeverageStore();

const creamerSurfaceStyle = computed(() => ({
  background: mugColor,
}));

const foamStyle = computed(() => {
  switch (beverageStore.selectedCreamer.name) {
    case "Milk":
      return { background: "#eef4fb" };
    case "Cream":
      return { background: "#fff4dc" };
    case "Half & Half":
      return { background: "#fff0c9" };
    default:
      return { background: "transparent" };
  }
});
</script>
<style lang="scss" scoped>
.froth {
  overflow: visible;
  transform: translateY(400%);
  position: relative;
  height: 20%;
  width: 100%;
  background-color: transparent;
  animation: pour-tea 2s 2s forwards;
}
.foam {
  display: block;
  background: #e4e0d2;
  border-radius: 30px;
  height: 40px;
  width: 40px;
  position: absolute;
}

.foam:nth-child(1) {
  top: 0px;
  left: -3px;
}

.foam:nth-child(2) {
  top: 0px;
  left: 55px;
}

.foam:nth-child(3) {
  width: 30px;
  height: 30px;
  border-radius: 40px;
  top: 3px;
  left: 30px;
}

.foam:nth-child(4) {
  width: 30px;
  height: 30px;
  border-radius: 45px;
  top: 5px;
  right: -2px;
}

.foam:nth-child(5) {
  top: 2px;
  right: 10px;
}
</style>
