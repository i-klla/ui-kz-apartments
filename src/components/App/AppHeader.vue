<script setup lang="ts">

</script>

<template>
  <div class="app-header">
    <div class="app-logo">
      <img class="app-logo__img" src="/logo.png" alt="">
      <p>Shanyraq</p>
    </div>
    <a-button>Войти</a-button>
  </div>
</template>

<style scoped lang="scss">
.app-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 0;
  border-bottom: 1px solid #eee;
}
.app-logo {
  display: flex;
  align-items: center;
  gap: 8px;

  &__img {
    height: 40px;
    width: 40px;
  }
}
</style>
