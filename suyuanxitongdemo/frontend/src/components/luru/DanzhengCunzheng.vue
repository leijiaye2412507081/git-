<template>
  <el-card shadow="never" class="sy-kapian">
    <template #header>
      <div class="sy-mokuaitoubu">
        <span class="sy-mokuaibiaoti">电子单证存证</span>
        <span class="shuoming">链下保存原件 + 提取 SHA-256 指纹供上链</span>
      </div>
    </template>

    <div class="shangchuanqu">
      <el-upload class="danzheng-shangchuan" drag :auto-upload="false" :limit="1"
        accept=".pdf,.doc,.docx,.jpg,.jpeg,.png" :on-change="onWenjianChange" :on-exceed="onChaochu">
        <el-icon class="el-icon--upload"><UploadFilled /></el-icon>
        <div class="el-upload__text">将单证文件拖到此处，或<em>点击选择</em></div>
        <template #tip>
          <div class="el-upload__tip">支持 PDF/Word/图片，单个文件不超过 10MB</div>
        </template>
      </el-upload>
      <div class="caozuo-lan">
        <el-button type="primary" :loading="shangchuanZhong" :disabled="!dangqianWenjian" @click="shangchuan">
          上传并生成指纹
        </el-button>
      </div>
    </div>

    <el-alert v-if="zuiXinHash" :title="`最新存证指纹：${zuiXinHash}`" type="success" show-icon :closable="false" class="sy-jianju-shang" />

    <el-table :data="danzhengLiebiao" border stripe class="sy-biaoge-man sy-jianju-shang" empty-text="暂无已存证单证">
      <el-table-column prop="danzhengMingcheng" label="单证名称" min-width="180" />
      <el-table-column label="SHA-256 指纹" min-width="220">
        <template #default="{ row }">
          <span class="sy-dengkuan">{{ syDuanHaxi(row.danzhengHash, 14, 10) }}</span>
        </template>
      </el-table-column>
      <el-table-column label="大小" width="100">
        <template #default="{ row }">{{ syGeshihuaWenjianDaxiao(row.wenjianDaxiao) }}</template>
      </el-table-column>
      <el-table-column label="上传时间" width="180">
        <template #default="{ row }">{{ syGeshihuaShijian(row.shangchuanShijian) }}</template>
      </el-table-column>
      <el-table-column label="操作" width="110" align="center">
        <template #default="{ row }">
          <el-link type="primary" :href="pinjieXiazaiDizhi(row.danzhengBianhao)" target="_blank">下载原件</el-link>
        </template>
      </el-table-column>
    </el-table>
  </el-card>
</template>

<script setup>
import { onMounted, ref } from 'vue';
import { ElMessage } from 'element-plus';
import { UploadFilled } from '@element-plus/icons-vue';
import { huoquDanzhengLiebiao, shangchuanDanzhengWenjian, pinjieXiazaiDizhi } from '../../api/danzhengApi.js';
import { syDuanHaxi, syGeshihuaWenjianDaxiao, syGeshihuaShijian } from '../../gongju/syGeshihua.js';

const shangchuanZhong = ref(false);
const dangqianWenjian = ref(null);
const zuiXinHash = ref('');
const danzhengLiebiao = ref([]);

function onWenjianChange(file) {
  dangqianWenjian.value = file.raw || null;
}
function onChaochu() {
  ElMessage.warning('一次仅可上传一个单证文件');
}

async function shuaxinLiebiao() {
  try {
    const jieguo = await huoquDanzhengLiebiao();
    danzhengLiebiao.value = jieguo.shuju || [];
  } catch (err) {
    ElMessage.error(err.message || '加载单证列表失败');
  }
}

async function shangchuan() {
  if (!dangqianWenjian.value) {
    ElMessage.warning('请先选择单证文件');
    return;
  }
  shangchuanZhong.value = true;
  try {
    const jieguo = await shangchuanDanzhengWenjian(dangqianWenjian.value);
    zuiXinHash.value = jieguo.shuju?.danzhengHash || '';
    ElMessage.success('单证存证成功，已生成 SHA-256 指纹');
    await shuaxinLiebiao();
  } catch (err) {
    ElMessage.error(err.message || '单证上传失败');
  } finally {
    shangchuanZhong.value = false;
  }
}

onMounted(shuaxinLiebiao);
</script>

<style scoped>
.shuoming {
  font-size: 12px;
  color: var(--sy-cizi);
}
.shangchuanqu {
  display: flex;
  align-items: flex-start;
  gap: 20px;
  flex-wrap: wrap;
}
.danzheng-shangchuan {
  width: 100%;
  max-width: 420px;
}
.caozuo-lan {
  padding-top: 8px;
}
</style>
