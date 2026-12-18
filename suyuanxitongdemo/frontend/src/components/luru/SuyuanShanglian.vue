<template>
  <el-card shadow="never" class="sy-kapian">
    <template #header>
      <div class="sy-mokuaitoubu">
        <span class="sy-mokuaibiaoti">流转事件上链</span>
        <span class="shuoming">后端按角色 Ed25519 签名后路由到对应链节点出块</span>
      </div>
    </template>

    <el-form :model="biaodan" label-width="110px" class="shanglianbiaodan">
      <el-row :gutter="16">
        <el-col :xs="24" :md="12">
          <el-form-item label="溯源码" required>
            <el-select v-model="biaodan.suyuanMa" filterable placeholder="选择已建档商品" style="width: 100%">
              <el-option v-for="item in shangpinLiebiao" :key="item.suyuanMa"
                :label="`${item.suyuanMa} · ${item.shangpinMingcheng}`" :value="item.suyuanMa" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :xs="24" :md="12">
          <el-form-item label="操作角色" required>
            <el-select v-model="biaodan.caozuoJuese" placeholder="选择操作角色" style="width: 100%" @change="onJueseChange">
              <el-option v-for="j in jueseXuanxiangLiebiao" :key="j.juese"
                :label="j.mingcheng" :value="j.juese" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :xs="24" :md="12">
          <el-form-item label="流转环节" required>
            <el-select v-model="biaodan.huanjie" placeholder="选择流转环节" style="width: 100%">
              <el-option v-for="h in yunxuHuanjie" :key="h"
                :label="huanjieMingchengZidian[h] || h" :value="h" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :xs="24" :md="12">
          <el-form-item label="操作地点" required>
            <el-input v-model="biaodan.didian" placeholder="例如 海口综合保税区查验场" />
          </el-form-item>
        </el-col>
        <el-col :xs="24" :md="12">
          <el-form-item label="单证指纹">
            <el-input v-model="biaodan.danzhengHash" placeholder="可选，来自单证存证 SHA-256" />
          </el-form-item>
        </el-col>
        <el-col :xs="24" :md="12">
          <el-form-item label="备注">
            <el-input v-model="biaodan.beizhu" placeholder="可选备注信息" />
          </el-form-item>
        </el-col>
      </el-row>
      <el-form-item>
        <el-button type="primary" :loading="tijiaoZhong" @click="tijiaoShijian">提交上链</el-button>
        <el-button @click="chongzhi">重置</el-button>
      </el-form-item>
    </el-form>

    <el-alert v-if="shanglianJieguo" :title="shanglianJieguo.xiaoxi" type="success" show-icon :closable="false" class="sy-jianju-shang" />
  </el-card>
</template>

<script setup>
import { onMounted, ref } from 'vue';
import { ElMessage } from 'element-plus';
import { huoquShangpinLiebiao } from '../../api/shangpinApi.js';
import { tijiaoSuyuanShijian } from '../../api/suyuanApi.js';
import { huanjieMingchengZidian, jueseXuanxiangLiebiao, syHuoquJuesePeizhi } from '../../peizhi/jueseZidian.js';

const tijiaoZhong = ref(false);
const shangpinLiebiao = ref([]);
const shanglianJieguo = ref(null);
const yunxuHuanjie = ref([]);

const kongBiaodan = () => ({
  suyuanMa: '',
  caozuoJuese: '',
  huanjie: '',
  didian: '',
  danzhengHash: '',
  beizhu: '',
});
const biaodan = ref(kongBiaodan());

function onJueseChange() {
  const peizhi = syHuoquJuesePeizhi(biaodan.value.caozuoJuese);
  yunxuHuanjie.value = peizhi?.yunxuHuanjie || [];
  biaodan.value.huanjie = '';
  if (peizhi && !biaodan.value.didian) {
    biaodan.value.didian = peizhi.morenDidian || '';
  }
}

async function shuaxinShangpin() {
  try {
    const jieguo = await huoquShangpinLiebiao();
    shangpinLiebiao.value = jieguo.shuju || [];
  } catch (err) {
    console.log('=-=-=-=-=-=', '加载商品列表失败:', err.message);
  }
}

async function tijiaoShijian() {
  const b = biaodan.value;
  if (!b.suyuanMa || !b.caozuoJuese || !b.huanjie || !b.didian) {
    ElMessage.warning('溯源码、操作角色、流转环节、操作地点均为必填项');
    return;
  }
  tijiaoZhong.value = true;
  try {
    const jieguo = await tijiaoSuyuanShijian({ ...b });
    shanglianJieguo.value = jieguo;
    ElMessage.success(`上链成功，区块 #${jieguo.qukuai?.index}`);
  } catch (err) {
    ElMessage.error(err.message || '上链失败');
  } finally {
    tijiaoZhong.value = false;
  }
}

function chongzhi() {
  biaodan.value = kongBiaodan();
  yunxuHuanjie.value = [];
  shanglianJieguo.value = null;
}

onMounted(shuaxinShangpin);
</script>

<style scoped>
.shuoming {
  font-size: 12px;
  color: var(--sy-cizi);
}
.shanglianbiaodan {
  margin-bottom: 8px;
}
</style>
