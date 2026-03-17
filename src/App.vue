<template>
  <div>
    <Beverage :isIced="currentTemp === 'Cold'" :base="currentBase" :creamer="currentCreamer" :syrup="currentSyrup" />
    <ul>
      <li>
        <template v-for="temp in temps" :key="temp">
          <label>
            <input type="radio" name="temperature" v-model="currentTemp" :value="temp" />
            {{ temp }}
          </label>
        </template>
      </li>

      <li>
        <template v-for="base in bases" :key="base.id">
          <label>
            <input type="radio" name="base" v-model="currentBase" :value="base" />
            {{ base.name }}
          </label>
        </template>
      </li>

      <li>
        <template v-for="creamer in creamers" :key="creamer.id">
          <label>
            <input type="radio" name="creamer" v-model="currentCreamer" :value="creamer" />
            {{ creamer.name }}
          </label>
        </template>
      </li>

      <li>
        <template v-for="syrup in syrups" :key="syrup.id">
          <label>
            <input type="radio" name="syrup" v-model="currentSyrup" :value="syrup" />
            {{ syrup.name }}
          </label>
        </template>
      </li>
    </ul>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";
import Beverage from "./components/Beverage.vue";
import { temps, bases, creamers, syrups, currentTemp } from "./stores/beverage";

const currentBase = ref(bases.value[2]);
const currentCreamer = ref(creamers.value[0]);
const currentSyrup = ref(syrups.value[0]);
</script>

<style lang="scss">
body,
html {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100%;
  background-color: #6e4228;
  background: linear-gradient(to bottom, #6e4228 0%, #956f5a 100%);
  font-family: sans-serif;
  color: white;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  margin-bottom: 1rem;
}

label {
  margin-right: 10px;
  cursor: pointer;
}
</style>