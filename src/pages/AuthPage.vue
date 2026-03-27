<template>
  <q-page class="flex flex-center q-pa-md">
    <q-card style="width: 400px; max-width: 90vw">
      <q-tabs
        v-model="tab"
        dense
        class="text-grey"
        active-color="primary"
        indicator-color="primary"
        align="justify"
      >
        <q-tab name="login" label="登入" />
        <q-tab name="register" label="註冊" />
      </q-tabs>

      <q-separator />

      <q-tab-panels v-model="tab" animated>
        <!-- 登入區塊 -->
        <q-tab-panel name="login">
          <q-input v-model="email" label="Email" />
          <q-input v-model="password" label="密碼" type="password" />
          <q-btn color="primary" label="登入" class="q-mt-lg full-width" to="/dashboard" />
        </q-tab-panel>

        <!-- 註冊區塊 -->
        <q-tab-panel name="register">
          <q-input v-model="email" label="Email" />
          <q-input v-model="password" label="密碼" type="password" />
          <q-input v-model="nickname" label="暱稱 (選填)" />
          <q-btn color="primary" label="註冊" class="q-mt-lg full-width" to="/preferences" />
        </q-tab-panel>
      </q-tab-panels>
    </q-card>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const tab = ref('login')
const email = ref('')
const password = ref('')
const nickname = ref('')
</script>
