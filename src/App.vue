<script setup lang="ts">
import AppSidebar from './components/AppSidebar.vue';
</script>

<template>
  <div class="layout">
    <AppSidebar />
    <main class="layout__main">
      123
      <div class="layout__content">123</div>
    </main>
  </div>
</template>

<style scoped>
.layout {
  display: flex;
  height: 100vh;
}

.layout__main {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.layout__content {
  padding: 24px;
}
</style>
