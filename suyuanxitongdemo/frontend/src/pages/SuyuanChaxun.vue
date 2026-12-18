<template>
  <div class="suyuanchaxun sy-yemian">
    <div class="sy-yemiantoubu">
      <div>
        <h2 class="sy-yemianbiaoti">扫码溯源与验真</h2>
        <p class="sy-fubiaoti">按溯源码聚合全链流转时间轴，并验真电子单证原件</p>
      </div>
    </div>

    <el-tabs v-model="dangqianTab" class="sy-jianju-shang chaxun-tabs">
      <el-tab-pane label="流转时间轴" name="shijianzhou">
        <SuyuanShijianzhou :suyuan-ma="chaxunMa" />
      </el-tab-pane>
      <el-tab-pane label="单证验真" name="heyan">
        <DanzhengHeyan />
      </el-tab-pane>
    </el-tabs>

    <el-card shadow="never" class="sy-kapian sy-jianju-shang">
      <div class="suoma-gongju">
        <el-input v-model="suyuanMa" placeholder="输入溯源码，例如 FTP-2026-0001" clearable style="max-width: 320px" />
        <el-button type="primary" @click="yingyongSuyuanMa">应用溯源码</el-button>
      </div>
    </el-card>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import SuyuanShijianzhou from '../components/chaxun/SuyuanShijianzhou.vue';
import DanzhengHeyan from '../components/chaxun/DanzhengHeyan.vue';

const dangqianTab = ref('shijianzhou');
const suyuanMa = ref('');
const chaxunMa = ref('');

function yingyongSuyuanMa() {
  chaxunMa.value = suyuanMa.value.trim();
  dangqianTab.value = 'shijianzhou';
}
</script>

<style scoped>
.chaxun-tabs :deep(.el-tabs__content) {
  overflow: visible;
}
.suoma-gongju {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}
</style>
