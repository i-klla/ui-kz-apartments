<script setup lang="ts">
import { RouterView } from 'vue-router'
import AppHeader from '@/components/App/AppHeader.vue'
</script>

<template>
  <div class="app-layout">
    <AppHeader />
    <RouterView />
  </div>
</template>

<style>
#app {
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
}
.app-layout {
  display: flex;
  flex-direction: column;
  width: 100%;
  height: 100%;
  max-width: 1440px;
  flex-basis: 100%;
  padding: 0 20px;
}
p {
  margin-bottom: 0;
}
</style>
