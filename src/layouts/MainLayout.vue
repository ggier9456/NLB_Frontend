<template>
  <q-layout view="lHh Lpr lFf">
    <q-header elevated>
      <q-toolbar>
        <q-btn flat dense round icon="menu" aria-label="Menu" @click="toggleLeftDrawer" />

        <q-toolbar-title> AI 新聞摘要 </q-toolbar-title>

        <div>
          <q-btn flat dense round icon="person" to="/profile" />
        </div>
      </q-toolbar>
    </q-header>

    <q-drawer v-model="leftDrawerOpen" show-if-above bordered>
      <q-list>
        <q-item-label header> 選單 </q-item-label>

        <q-item clickable v-ripple to="/">
          <q-item-section avatar>
            <q-icon name="home" />
          </q-item-section>
          <q-item-section>首頁</q-item-section>
        </q-item>

        <q-item clickable v-ripple to="/dashboard">
          <q-item-section avatar>
            <q-icon name="dashboard" />
          </q-item-section>
          <q-item-section>今日摘要</q-item-section>
        </q-item>

        <q-item clickable v-ripple to="/preferences">
          <q-item-section avatar>
            <q-icon name="settings" />
          </q-item-section>
          <q-item-section>偏好設定</q-item-section>
        </q-item>

        <q-item clickable v-ripple to="/history">
          <q-item-section avatar>
            <q-icon name="history" />
          </q-item-section>
          <q-item-section>歷史回顧</q-item-section>
        </q-item>

        <q-separator />

        <q-item clickable v-ripple to="/auth">
          <q-item-section avatar>
            <q-icon name="login" />
          </q-item-section>
          <q-item-section>登入 / 註冊</q-item-section>
        </q-item>
      </q-list>
    </q-drawer>

    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>

<script setup>
import { ref } from 'vue'

const leftDrawerOpen = ref(false)

function toggleLeftDrawer() {
  leftDrawerOpen.value = !leftDrawerOpen.value
}
</script>
