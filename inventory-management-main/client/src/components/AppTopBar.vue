<template>
  <header class="topbar">
    <div class="topbar-left">
      <h2 class="page-title">{{ pageTitle }}</h2>
    </div>
    <div class="topbar-right">
      <LanguageSwitcher />
      <ProfileMenu
        @show-profile-details="$emit('show-profile-details')"
        @show-tasks="$emit('show-tasks')"
      />
    </div>
  </header>
</template>

<script>
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import LanguageSwitcher from './LanguageSwitcher.vue'
import ProfileMenu from './ProfileMenu.vue'

const PAGE_TITLES = {
  '/':            'Dashboard',
  '/inventory':   'Inventory',
  '/orders':      'Orders',
  '/spending':    'Finance & Spending',
  '/demand':      'Demand Forecast',
  '/reports':     'Reports',
  '/restocking':  'Restocking Planner',
}

export default {
  name: 'AppTopBar',
  components: { LanguageSwitcher, ProfileMenu },
  emits: ['show-profile-details', 'show-tasks'],
  setup() {
    const route = useRoute()
    const pageTitle = computed(() => PAGE_TITLES[route.path] ?? 'Dashboard')
    return { pageTitle }
  }
}
</script>

<style scoped>
.topbar {
  height: 64px;
  background: #ffffff;
  border-bottom: 1px solid #e2e8f0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 2rem;
  flex-shrink: 0;
  box-shadow: 0 1px 3px rgba(0,0,0,0.04);
}

.page-title {
  font-size: 1.125rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.02em;
}

.topbar-right {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}
</style>
