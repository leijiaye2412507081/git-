<template>
  <div class="liuzhuanluru sy-yemian">
    <div class="sy-yemiantoubu">
      <div>
        <h2 class="sy-yemianbiaoti">跨境流转与存证</h2>
        <p class="sy-fubiaoti">商品建档 → 流转事件上链 → 电子单证存证，全流程可信留痕</p>
      </div>
    </div>

    <el-tabs v-model="dangqianTab" class="sy-jianju-shang luru-tabs">
      <el-tab-pane label="商品建档" name="dangan">
        <ShangpinDangan />
      </el-tab-pane>
      <el-tab-pane label="流转上链" name="shanglian">
        <SuyuanShanglian />
      </el-tab-pane>
      <el-tab-pane label="单证存证" name="danzheng">
        <DanzhengCunzheng />
      </el-tab-pane>
    </el-tabs>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import ShangpinDangan from '../components/luru/ShangpinDangan.vue';
import SuyuanShanglian from '../components/luru/SuyuanShanglian.vue';
import DanzhengCunzheng from '../components/luru/DanzhengCunzheng.vue';

const dangqianTab = ref('dangan');
</script>

<style scoped>
.luru-tabs :deep(.el-tabs__content) {
  overflow: visible;
}
</style>
