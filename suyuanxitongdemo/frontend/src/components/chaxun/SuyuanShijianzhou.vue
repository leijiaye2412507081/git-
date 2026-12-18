<template>
  <div>
    <el-alert v-if="!suyuanMa" title="请输入溯源码查询完整跨境流转时间轴" type="info" show-icon :closable="false" />

    <template v-else>
      <div class="chaxun-gongju sy-jianju-shang sy-jianju-xia">
        <el-input v-model="benDiMa" placeholder="输入溯源码，例如 FTP-2026-0001" clearable style="max-width: 320px"
          @keyup.enter="chaxun" />
        <el-button type="primary" :loading="chaxunZhong" @click="chaxun">查询溯源</el-button>
      </div>

      <el-alert v-if="cuowuXinxi" :title="cuowuXinxi" type="warning" show-icon :closable="false" class="sy-jianju-xia" />

      <template v-if="jieguo">
        <el-card shadow="never" class="sy-kapian sy-jianju-xia">
          <template #header>
            <div class="sy-mokuaitoubu">
              <span class="sy-mokuaibiaoti">{{ jieguo.shangpinXinxi?.shangpinMingcheng || '商品信息' }}</span>
              <span class="shuoming">
                数据源 {{ jieguo.lianZhuangtai?.laiyuanMingcheng }} ·
                {{ jieguo.lianZhuangtai?.lianYouxiao ? '整链有效' : '账本异常' }} ·
                共 {{ jieguo.tongji?.zongJiluShu }} 条记录
              </span>
            </div>
          </template>
          <el-descriptions :column="3" border size="small">
            <el-descriptions-item label="溯源码">{{ jieguo.suyuanMa }}</el-descriptions-item>
            <el-descriptions-item label="商品编码">{{ jieguo.shangpinXinxi?.shangpinBianma || '-' }}</el-descriptions-item>
            <el-descriptions-item label="原产国">{{ jieguo.shangpinXinxi?.yuanchandi || '-' }}</el-descriptions-item>
            <el-descriptions-item label="已签名记录">{{ jieguo.tongji?.yiQianmingShu }} 条</el-descriptions-item>
            <el-descriptions-item label="单证存证">{{ jieguo.tongji?.danzhengShu }} 条</el-descriptions-item>
            <el-descriptions-item label="链上区块">{{ jieguo.lianZhuangtai?.zongQukuaiShu }} 块</el-descriptions-item>
          </el-descriptions>
        </el-card>

        <el-timeline>
          <el-timeline-item v-for="(shijian, idx) in jieguo.shijianzhou" :key="idx"
            :timestamp="syGeshihuaShijian(shijian.shijianchuo)" placement="top"
            :color="shijian.qianmingYouxiao === true ? '#28cd41' : '#ff9500'">
            <el-card shadow="never" class="sy-kapian">
              <div class="shijian-toubu">
                <strong>{{ shijian.huanjieMingcheng || shijian.huanjie }}</strong>
                <el-tag v-if="shijian.qianmingYouxiao === true" type="success" size="small">签名验真通过</el-tag>
                <el-tag v-else-if="shijian.youQianming" type="danger" size="small">签名异常</el-tag>
                <el-tag v-else type="info" size="small">历史无签名</el-tag>
              </div>
              <div class="shijian-xiangqing">
                <div><span class="bq">操作角色：</span>{{ shijian.jueseMingcheng || shijian.caozuoJuese }}</div>
                <div><span class="bq">地点：</span>{{ shijian.didian }}</div>
                <div v-if="shijian.danzhengMingcheng"><span class="bq">单证：</span>{{ shijian.danzhengMingcheng }}</div>
                <div v-if="shijian.danzhengHash"><span class="bq">指纹：</span><span class="sy-dengkuan">{{ syDuanHaxi(shijian.danzhengHash, 14, 10) }}</span></div>
                <div v-if="shijian.beizhu"><span class="bq">备注：</span>{{ shijian.beizhu }}</div>
                <div><span class="bq">区块：</span>#{{ shijian.qukuaiSuoyin }} · <span class="sy-dengkuan">{{ syDuanHaxi(shijian.qukuaiHash) }}</span></div>
              </div>
            </el-card>
          </el-timeline-item>
        </el-timeline>
      </template>
    </template>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue';
import { chaxunSuyuanShijianzhou } from '../../api/suyuanApi.js';
import { syDuanHaxi, syGeshihuaShijian } from '../../gongju/syGeshihua.js';

const props = defineProps({
  suyuanMa: { type: String, default: '' },
});

const benDiMa = ref(props.suyuanMa);
const chaxunZhong = ref(false);
const jieguo = ref(null);
const cuowuXinxi = ref('');

watch(() => props.suyuanMa, (v) => {
  benDiMa.value = v;
  if (v) {
    benDiMa.value = v;
    chaxun();
  } else {
    jieguo.value = null;
    cuowuXinxi.value = '';
  }
}, { immediate: true });

async function chaxun() {
  const ma = (benDiMa.value || '').trim();
  if (!ma) {
    ElMessageWarning();
    return;
  }
  chaxunZhong.value = true;
  cuowuXinxi.value = '';
  jieguo.value = null;
  try {
    jieguo.value = await chaxunSuyuanShijianzhou(ma);
  } catch (err) {
    cuowuXinxi.value = err.message || '查询失败，请确认溯源码是否正确';
  } finally {
    chaxunZhong.value = false;
  }
}

function ElMessageWarning() {
  cuowuXinxi.value = '请输入溯源码后再查询';
}
</script>

<style scoped>
.chaxun-gongju {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}
.shuoming {
  font-size: 12px;
  color: var(--sy-cizi);
}
.shijian-toubu {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 8px;
}
.shijian-xiangqing {
  display: flex;
  flex-direction: column;
  gap: 4px;
  font-size: 13px;
  color: var(--sy-zhuzi);
}
.bq {
  color: var(--sy-cizi);
}
</style>
