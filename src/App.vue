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

<style lang="scss" scoped>
.layout {
  display: flex;
  min-height: 100vh;
}

.layout__main {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.layout__content {
  padding: 30px 50px;
  background-color: #F0F0F7;
  flex-grow: 1;
}
</style>
