<template>
  <q-page class="flex flex-center column q-pa-md text-center">
    <div class="text-h3 q-mb-md font-weight-bold text-primary">每天 3 分鐘，AI 幫你讀懂世界</div>
    <div class="text-subtitle1 q-mb-xl text-grey-8">
      掃描即可體驗最新一則新聞摘要，用最少的時間掌握全球脈動。
    </div>

    <q-card class="q-pa-lg q-mb-xl shadow-2" style="max-width: 400px; width: 100%">
      <q-card-section>
        <q-icon name="qr_code_scanner" size="120px" color="primary" />
        <div class="text-h6 q-mt-md">掃描加 LINE 機器人</div>
        <div class="text-body2 text-grey">馬上接收今日第一手 AI 整理資訊</div>
      </q-card-section>
    </q-card>

    <div>
      <q-btn
        color="primary"
        label="註冊會員登入"
        to="/auth"
        size="lg"
        icon-right="arrow_forward"
        unelevated
        class="q-px-xl"
      />
      <div class="q-mt-sm text-caption text-grey">客製化你的專屬新聞來源與主題</div>
    </div>
  </q-page>
</template>

<script setup></script>
