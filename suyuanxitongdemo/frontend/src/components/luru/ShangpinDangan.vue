<template>
  <el-card shadow="never" class="sy-kapian">
    <template #header>
      <div class="sy-mokuaitoubu">
        <span class="sy-mokuaibiaoti">跨境商品批次建档</span>
        <span class="shuoming">建档后溯源码方可用于流转上链</span>
      </div>
    </template>

    <el-form :model="biaodan" label-width="110px" class="danganbiaodan">
      <el-row :gutter="16">
        <el-col :xs="24" :md="12">
          <el-form-item label="商品编码" required>
            <el-input v-model="biaodan.shangpinBianma" placeholder="例如 SP-AUS-MILK-001" />
          </el-form-item>
        </el-col>
        <el-col :xs="24" :md="12">
          <el-form-item label="商品名称" required>
            <el-input v-model="biaodan.shangpinMingcheng" placeholder="例如 澳洲进口成人奶粉" />
          </el-form-item>
        </el-col>
        <el-col :xs="24" :md="12">
          <el-form-item label="原产国">
            <el-input v-model="biaodan.yuanchandi" placeholder="默认 澳大利亚" />
          </el-form-item>
        </el-col>
        <el-col :xs="24" :md="12">
          <el-form-item label="规格">
            <el-input v-model="biaodan.guige" placeholder="默认 标准包装" />
          </el-form-item>
        </el-col>
        <el-col :xs="24" :md="12">
          <el-form-item label="批次号">
            <el-input v-model="biaodan.piciHao" placeholder="留空自动生成" />
          </el-form-item>
        </el-col>
        <el-col :xs="24" :md="12">
          <el-form-item label="溯源码">
            <el-input v-model="biaodan.suyuanMa" placeholder="留空自动生成 FTP-年-序号" />
          </el-form-item>
        </el-col>
      </el-row>
      <el-form-item>
        <el-button type="primary" :loading="tijiaoZhong" @click="tijiaoDangan">登记商品档案</el-button>
        <el-button @click="chongzhiBiaodan">重置</el-button>
      </el-form-item>
    </el-form>

    <el-table :data="shangpinLiebiao" border stripe class="sy-biaoge-man" empty-text="暂无商品档案，请先登记">
      <el-table-column prop="suyuanMa" label="溯源码" min-width="150" />
      <el-table-column prop="shangpinBianma" label="商品编码" min-width="140" />
      <el-table-column prop="shangpinMingcheng" label="商品名称" min-width="180" />
      <el-table-column prop="yuanchandi" label="原产国" width="120" />
      <el-table-column prop="piciHao" label="批次号" min-width="150" />
    </el-table>
  </el-card>
</template>

<script setup>
import { onMounted, ref } from 'vue';
import { ElMessage } from 'element-plus';
import { huoquShangpinLiebiao, chuangjianShangpinDangan } from '../../api/shangpinApi.js';

const tijiaoZhong = ref(false);
const shangpinLiebiao = ref([]);

const kongBiaodan = () => ({
  shangpinBianma: '',
  shangpinMingcheng: '',
  yuanchandi: '',
  guige: '',
  piciHao: '',
  suyuanMa: '',
});
const biaodan = ref(kongBiaodan());

async function shuaxinLiebiao() {
  try {
    const jieguo = await huoquShangpinLiebiao();
    shangpinLiebiao.value = jieguo.shuju || [];
  } catch (err) {
    ElMessage.error(err.message || '加载商品档案失败');
  }
}

async function tijiaoDangan() {
  if (!biaodan.value.shangpinBianma || !biaodan.value.shangpinMingcheng) {
    ElMessage.warning('商品编码与商品名称为必填项');
    return;
  }
  tijiaoZhong.value = true;
  try {
    const jieguo = await chuangjianShangpinDangan(biaodan.value);
    ElMessage.success(`建档成功，溯源码：${jieguo.shuju?.suyuanMa}`);
    biaodan.value = kongBiaodan();
    await shuaxinLiebiao();
  } catch (err) {
    ElMessage.error(err.message || '建档失败');
  } finally {
    tijiaoZhong.value = false;
  }
}

function chongzhiBiaodan() {
  biaodan.value = kongBiaodan();
}

onMounted(shuaxinLiebiao);
defineExpose({ shuaxinLiebiao });
</script>

<style scoped>
.shuoming {
  font-size: 12px;
  color: var(--sy-cizi);
}
.danganbiaodan {
  margin-bottom: 18px;
}
</style>
