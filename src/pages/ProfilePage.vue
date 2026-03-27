<template>
  <q-page class="q-pa-md">
    <div class="text-h4 q-mb-md">個人帳號設定</div>

    <q-card class="q-mb-lg" style="max-width: 500px">
      <q-card-section>
        <div class="text-h6 q-mb-md">基本資料</div>
        <q-input v-model="email" label="Email" class="q-mb-md" />
        <q-input v-model="password" label="新密碼 (選填)" type="password" />
        <q-btn color="primary" label="更新資料" class="q-mt-md" />
      </q-card-section>
    </q-card>

    <q-card style="max-width: 500px">
      <q-card-section>
        <div class="text-h6 q-mb-sm">LINE 帳號綁定</div>
        <q-chip color="negative" text-color="white" class="q-mb-md">目前狀態：未綁定</q-chip>

        <div class="text-center q-pa-md bg-grey-2 rounded-borders">
          <!-- 模擬個人專屬 QR Code 或連結 -->
          <q-icon name="qr_code" size="80px" color="primary" />
          <div class="q-mt-sm text-subtitle1">請掃描 QR Code 綁定您的 LINE 帳號</div>
          <div class="text-caption text-grey">綁定後才能透過 LINE 接收 AI 新聞推播</div>
        </div>
      </q-card-section>
    </q-card>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const email = ref('user@example.com')
const password = ref('')
</script>
