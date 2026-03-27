<template>
  <q-page class="q-pa-md">
    <div class="text-h4 q-mb-md">訂閱偏好設定</div>

    <div class="text-h6 q-mt-lg">1. 選擇感興趣的主題</div>
    <div class="q-gutter-sm q-mt-sm">
      <q-chip v-model:selected="tags.tech" color="primary" text-color="white" icon="computer"
        >科技</q-chip
      >
      <q-chip
        v-model:selected="tags.finance"
        color="positive"
        text-color="white"
        icon="attach_money"
        >金融</q-chip
      >
      <q-chip v-model:selected="tags.politics" color="negative" text-color="white" icon="policy"
        >政治</q-chip
      >
      <q-chip v-model:selected="tags.entertainment" color="warning" text-color="white" icon="movie"
        >娛樂</q-chip
      >
    </div>

    <q-separator class="q-my-lg" />

    <div class="text-h6">2. 選擇新聞來源</div>
    <q-list bordered separator class="q-mt-sm" style="max-width: 400px">
      <q-item tag="label" v-ripple>
        <q-item-section side top>
          <q-checkbox v-model="sources.bbc" />
        </q-item-section>
        <q-item-section>
          <q-item-label>BBC News</q-item-label>
        </q-item-section>
      </q-item>

      <q-item tag="label" v-ripple>
        <q-item-section side top>
          <q-checkbox v-model="sources.techcrunch" />
        </q-item-section>
        <q-item-section>
          <q-item-label>TechCrunch</q-item-label>
        </q-item-section>
      </q-item>
    </q-list>

    <q-separator class="q-my-lg" />

    <div class="text-h6">3. 設定推播時間</div>
    <div class="q-gutter-sm q-mt-sm">
      <q-radio v-model="pushTime" val="morning" label="早上 8:00" />
      <q-radio v-model="pushTime" val="evening" label="晚上 8:00" />
    </div>

    <q-btn color="primary" label="儲存設定" class="q-mt-xl" size="md" />
  </q-page>
</template>

<script setup>
import { reactive, ref } from 'vue'

const tags = reactive({
  tech: true,
  finance: false,
  politics: false,
  entertainment: false,
})

const sources = reactive({
  bbc: true,
  techcrunch: true,
})

const pushTime = ref('morning')
</script>
