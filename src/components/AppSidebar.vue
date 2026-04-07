<script setup lang="ts">
const sidebarMenuItems = [
  { name: 'Home', path: '/' },
  { name: 'Dashboard', path: '/dashboard' },
  { name: 'Inbox', path: '/inbox' },
  { name: 'Products', path: '/products' },
  { name: 'Invoices', path: '/invoices' },
  { name: 'Customers', path: '/customers' },
  { name: 'Chat Room', path: '/chat' },
  { name: 'Calendar', path: '/calendar', active: true },
  { name: 'Help Center', path: '/help' },
  { name: 'Settings', path: '/settings' },
]
</script>

<template>
  <aside class="sidebar">
    <div class="sidebar__logo">IMPEKABLE</div>
    <nav class="sidebar__nav">
      <a
        v-for="item in sidebarMenuItems"
        :href="item.path"
        :key="item.path"
        class="sidebar__item"
        :class="{ 'sidebar__item--active': item.name === 'Calendar' }">
        {{ item.name }}
      </a>
    </nav>
  </aside>
</template>

<style lang="scss" scoped>
.sidebar {
  width: 240px;
  background-color: #43425D;
  color: #fff;
  display: flex;
  flex-direction: column;
}

.sidebar__logo {
  padding: 24px;
  font-weight: bold;
  letter-spacing: 2px;
  background-color: #3C3B53;
}

.sidebar__nav {
  display: flex;
  flex-direction: column;
}

.sidebar__item {
  padding: 14px 24px;
  opacity: 0.7;
  cursor: pointer;
  color: white;
  text-decoration: none;
  border-left: 5px solid transparent;
}

.sidebar__item:hover {
  opacity: 1;
  background-color: #3c3b54;
}

.sidebar__item--active {
  background-color: #3C3B53;
  opacity: 1;
  border-color: #A3A0FB;
}
</style>
