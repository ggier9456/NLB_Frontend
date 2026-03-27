<template>
  <q-page class="q-pa-md">
    <div class="text-h4 q-mb-md">歷史回顧</div>

    <div class="row q-col-gutter-md">
      <div class="col-12 col-md-auto">
        <q-date v-model="selectedDate" mask="YYYY-MM-DD" color="primary" />
      </div>

      <div class="col-12 col-md">
        <q-card>
          <q-card-section>
            <div class="text-h6 text-primary">
              {{ selectedDate ? `${selectedDate} 的摘要` : '請由左側選擇日期' }}
            </div>
            <div class="q-mt-md text-body1" v-if="selectedDate">
              當日的新聞內容、重點摘要與反饋將顯示於此...
            </div>
            <div class="q-mt-md text-grey" v-else>尚未選擇任何日期。</div>
          </q-card-section>
        </q-card>
      </div>
    </div>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

// 預設選擇今天
const today = new Date()
const selectedDate = ref(
  `${today.getFullYear()}-${String(today.getMonth() + 1).padStart(2, '0')}-${String(today.getDate()).padStart(2, '0')}`,
)
</script>
