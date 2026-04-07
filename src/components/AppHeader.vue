<template>
  <header class="header">
    <label class="header__search">
      <img src="@/assets/icons/icon-search.svg" alt="Search icon">
      <input class="header__search-input" placeholder="Search transactions, invoices or help" />
    </label>
    <div class="header__right">
      <div class="header__user">John Doe</div>
    </div>
  </header>
</template>

<style lang="scss" scoped>
.header {
  height: 70px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 24px;
  box-shadow: 0px 2px 6px #0000000A;
}

.header__search {
  display: flex;
  align-items: center;
}

.header__search-input {
  width: 300px;
  padding: 8px 12px;
  border: none;
  outline: none;
}

.header__right {
  display: flex;
  align-items: center;
}

.header__user {
  font-weight: 500;
}
</style>
