<template>
  <el-card shadow="never" class="sy-kapian">
    <template #header>
      <div class="sy-mokuaitoubu">
        <span class="sy-mokuaibiaoti">单证防伪验真</span>
        <span class="shuoming">重算上传文件 SHA-256 与链上存证指纹比对</span>
      </div>
    </template>

    <el-form label-width="110px" class="heyanbiaodan">
      <el-form-item label="关联溯源码">
        <el-input v-model="suyuanMa" placeholder="可选，限定某溯源码的存证记录" />
      </el-form-item>
      <el-form-item label="待验真文件">
        <el-upload class="danzheng-shangchuan" drag :auto-upload="false" :limit="1"
          accept=".pdf,.doc,.docx,.jpg,.jpeg,.png" :on-change="onWenjianChange" :on-exceed="onChaochu">
          <el-icon class="el-icon--upload"><UploadFilled /></el-icon>
          <div class="el-upload__text">将待验真单证拖到此处，或<em>点击选择</em></div>
        </el-upload>
      </el-form-item>
      <el-form-item>
        <el-button type="primary" :loading="heyanZhong" :disabled="!dangqianWenjian" @click="heyan">开始验真</el-button>
      </el-form-item>
    </el-form>

    <el-alert v-if="jieguo" :title="jieguo.xiaoxi"
      :type="jieguo.heyanTongguo ? 'success' : 'warning'" show-icon :closable="false" />

    <div v-if="jieguo" class="jieguo-xiangqing sy-jianju-shang">
      <div><span class="bq">验真状态：</span>{{ jieguo.zhuangtai }}</div>
      <div><span class="bq">文件指纹：</span><span class="sy-dengkuan">{{ syDuanHaxi(jieguo.shangchuanHash, 14, 10) }}</span></div>
      <div><span class="bq">链状态：</span>{{ jieguo.lianYouxiao ? '整链有效' : '账本异常' }}</div>
    </div>

    <el-table v-if="jieguo?.pipeiJilu?.length" :data="jieguo.pipeiJilu" border stripe class="sy-biaoge-man sy-jianju-shang" empty-text="无匹配记录">
      <el-table-column prop="suyuanMa" label="溯源码" min-width="140" />
      <el-table-column prop="huanjieMingcheng" label="环节" min-width="140" />
      <el-table-column prop="caozuoJuese" label="操作角色" min-width="120" />
      <el-table-column label="区块" width="90">
        <template #default="{ row }">#{{ row.qukuaiSuoyin }}</template>
      </el-table-column>
    </el-table>
  </el-card>
</template>

<script setup>
import { ref } from 'vue';
import { ElMessage } from 'element-plus';
import { UploadFilled } from '@element-plus/icons-vue';
import { heyanDanzhengWenjian } from '../../api/danzhengApi.js';
import { syDuanHaxi } from '../../gongju/syGeshihua.js';

const suyuanMa = ref('');
const dangqianWenjian = ref(null);
const heyanZhong = ref(false);
const jieguo = ref(null);

function onWenjianChange(file) {
  dangqianWenjian.value = file.raw || null;
}
function onChaochu() {
  ElMessage.warning('一次仅可验真一个文件');
}

async function heyan() {
  if (!dangqianWenjian.value) {
    ElMessage.warning('请先选择待验真的单证文件');
    return;
  }
  heyanZhong.value = true;
  try {
    jieguo.value = await heyanDanzhengWenjian(dangqianWenjian.value, suyuanMa.value);
  } catch (err) {
    ElMessage.error(err.message || '验真失败');
  } finally {
    heyanZhong.value = false;
  }
}
</script>

<style scoped>
.shuoming {
  font-size: 12px;
  color: var(--sy-cizi);
}
.danzheng-shangchuan {
  width: 100%;
  max-width: 420px;
}
.jieguo-xiangqing {
  display: flex;
  flex-direction: column;
  gap: 5px;
  font-size: 13px;
}
.bq {
  color: var(--sy-cizi);
}
</style>
