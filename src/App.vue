<script setup lang="ts">
import AppHeader from './components/AppHeader.vue';
import AppSidebar from './components/AppSidebar.vue';
import CalendarView from './components/CalendarView.vue';
</script>

<template>
  <div class="layout">
    <AppSidebar />
    <main class="layout__main">
      <AppHeader />
      <div class="layout__content">
        <CalendarView />
      </div>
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
