<template>
  <el-config-provider size="large">
    <div class="app-container">
      <!-- Header Section -->
      <div class="header-section">
        <div class="header-content">
          <div class="header-title-area">
            <div class="icon-wrapper">
              <el-icon :size="32" color="#409EFF"><Lock /></el-icon>
            </div>
            <div class="title-text">
              <h1 class="main-title">密码算法 Web 演示平台</h1>
              <span class="sub-title">Cryptographic Algorithm Demonstration Platform</span>
            </div>
            <span v-if="selectedAlgorithm" class="algorithm-badge">{{ selectedAlgorithm.label }}</span>
          </div>
          <div class="header-actions">
            <el-button type="primary" plain round @click="helpVisible = true">
              <el-icon class="el-icon--left"><QuestionFilled /></el-icon> 说明
            </el-button>
            <el-button type="warning" plain round @click="handleResetAll">
              <el-icon class="el-icon--left"><Refresh /></el-icon> 重置
            </el-button>
          </div>
        </div>
      </div>
      
      <div class="container">
        <el-main class="main-content">
          <el-row :gutter="24">
            <el-col :span="14">
              <el-card class="operation-card" shadow="hover">
                <template #header>
                  <div class="card-header">
                    <span class="section-title">
                      <el-icon><Operation /></el-icon> 演示流程
                    </span>
                  </div>
                </template>
                
                <!-- Steps -->
                <div class="steps-wrapper">
                  <el-steps :active="currentStep" finish-status="success" align-center>
                    <el-step title="算法选择" description="选择类型" />
                    <el-step title="密钥管理" description="生成/配置" />
                    <el-step title="加解密" description="验证结果" />
                  </el-steps>
                </div>

                <el-divider />

                <!-- Components -->
                <div class="component-area">
                  <AlgorithmSelector 
                    ref="algoSelectorRef"
                    @change="handleAlgorithmChange" 
                  />
                  
                  <transition name="fade" mode="out-in">
                    <div v-if="selectedAlgorithm" class="dynamic-section">
                      <el-divider content-position="left">配置参数</el-divider>
                      <KeyManager 
                        :algorithm="selectedAlgorithm" 
                        v-model:keyData="keyData"
                        @key-generated="handleKeyGenerated"
                      />
                    </div>
                  </transition>
                  
                  <transition name="fade" mode="out-in">
                    <div v-if="isKeyReady" class="dynamic-section">
                      <el-divider content-position="left">核心操作</el-divider>
                      <CryptoOperation 
                        :algorithm="selectedAlgorithm"
                        :keyData="keyData"
                        @encrypt="handleEncrypt"
                        @decrypt="handleDecrypt"
                      />
                    </div>
                  </transition>
                </div>
                
              </el-card>
            </el-col>
            
            <el-col :span="10">
              <ResultDisplay 
                :logs="logs"
                :results="results"
                @clear="handleClearResults"
              />
            </el-col>
          </el-row>
        </el-main>
      </div>

      <!-- Help Dialog -->
      <el-dialog v-model="helpVisible" title="演示平台使用说明" width="600px">
        <div class="help-content">
          <h4><el-icon><Guide /></el-icon> 操作指南</h4>
          <ol>
            <li><strong>选择算法：</strong> 从下拉菜单中选择对称、非对称或哈希算法。</li>
            <li><strong>生成密钥：</strong> 根据算法要求，自动生成或手动输入密钥/IV。</li>
            <li><strong>加解密演示：</strong> 输入明文，点击加密生成密文；点击解密还原明文并验证。</li>
          </ol>
          <el-alert title="本平台仅供演示学习，请勿在生产环境使用生成的密钥。" type="warning" :closable="false" show-icon />
        </div>
      </el-dialog>
    </div>
  </el-config-provider>
</template>

<script setup>
import { ref, computed } from 'vue'
import { bufferToHex } from './utils/crypto'
import AlgorithmSelector from './components/AlgorithmSelector.vue'
import KeyManager from './components/KeyManager.vue'
import CryptoOperation from './components/CryptoOperation.vue'
import ResultDisplay from './components/ResultDisplay.vue'
import { ElMessage } from 'element-plus'

const currentStep = ref(0)
const selectedAlgorithm = ref(null)
const keyData = ref(null)
const results = ref({
  original: '',
  encrypted: '',
  decrypted: '',
  isMatch: null
})
const lastAuth = ref(null)
const logs = ref([])
const helpVisible = ref(false)
const algoSelectorRef = ref(null)

const isKeyReady = computed(() => {
  if (!selectedAlgorithm.value) return false
  if (selectedAlgorithm.value.category === 'hash') return true
  return !!keyData.value
})

const handleAlgorithmChange = (algo) => {
  selectedAlgorithm.value = algo
  keyData.value = null
  results.value = { original: '', encrypted: '', decrypted: '', isMatch: null }
  currentStep.value = 1
  lastAuth.value = null
  addLog(`选择了算法: ${algo.label}`)
}

const handleKeyGenerated = (keyInfo) => {
  keyData.value = keyInfo
  currentStep.value = 2
  lastAuth.value = null
  addLog(`密钥已生成/配置: ${keyInfo.summary || '完成'}`)
}

const handleEncrypt = (result) => {
  const prev = lastAuth.value
  results.value.original = result.plaintext
  results.value.encrypted = result.ciphertext
  results.value.decrypted = ''
  if (selectedAlgorithm.value && selectedAlgorithm.value.category === 'hmac') {
    const keyBuf = keyData.value?.rawKey
    const keyFingerprint = keyBuf ? bufferToHex(keyBuf) : ''
    if (prev && prev.keyFingerprint === keyFingerprint && prev.message === result.plaintext) {
      results.value.isMatch = prev.signature === result.ciphertext
    } else if (prev) {
      results.value.isMatch = false
    } else {
      results.value.isMatch = null
    }
    lastAuth.value = { keyFingerprint, message: result.plaintext, signature: result.ciphertext }
  } else {
    results.value.isMatch = null
  }
  if (currentStep.value < 3) {
    currentStep.value = 3
  }
  addLog(`操作完成: ${result.summary || '成功'}`)
}

const handleDecrypt = (result) => {
  results.value.decrypted = result.plaintext
  results.value.isMatch = results.value.original === results.value.decrypted
  // 核心修复：执行操作后，步骤条进入完成态
  if (currentStep.value < 3) {
    currentStep.value = 3
  }
  addLog(`解密完成: ${result.summary || '成功'}`)
}

const handleClearResults = () => {
  results.value = { original: '', encrypted: '', decrypted: '', isMatch: null }
  addLog('已清空结果')
}

const handleResetAll = () => {
  selectedAlgorithm.value = null
  keyData.value = null
  handleClearResults()
  logs.value = []
  currentStep.value = 0
  // Reset child component state if needed (e.g. selector)
  if (algoSelectorRef.value) {
    algoSelectorRef.value.selected = ''
  }
  addLog('演示已重置')
  ElMessage.success('演示已重置')
}

const addLog = (msg) => {
  const time = new Date().toLocaleString()
  logs.value.unshift(`[${time}] ${msg}`)
}
</script>

<style scoped>
.app-container {
  max-width: 1600px;
  margin: 0 auto;
  min-height: 100vh;
  background: linear-gradient(135deg, #a1c4fd 0%, #c2e9fb 100%);
  padding: 20px;
}

/* Header Styling */
.header-section {
  background: rgba(255, 255, 255, 0.15);
  color: white;
  padding: 20px 30px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  margin-bottom: 20px;
  border-radius: 16px;
  backdrop-filter: blur(6px);
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  max-width: 1400px;
  margin: 0 auto;
}

.header-title-area {
  display: flex;
  align-items: center;
  gap: 12px;
}

.icon-wrapper {
  background: rgba(255, 255, 255, 0.25);
  padding: 10px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.title-text {
  display: flex;
  flex-direction: column;
}

.main-title {
  font-size: 24px;
  font-weight: 600;
  margin: 0;
  line-height: 1.2;
  letter-spacing: 1px;
}

.sub-title {
  font-size: 12px;
  opacity: 0.8;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  margin-top: 4px;
}

.algorithm-badge {
  display: inline-block;
  background: linear-gradient(45deg, #3498db, #2980b9);
  color: #fff;
  padding: 6px 12px;
  border-radius: 16px;
  font-size: 12px;
  font-weight: 600;
  margin-left: 12px;
}

.header-actions {
  display: flex;
  gap: 10px;
}

/* Main Content Styling */
.container {
  max-width: 1400px;
  margin: 0 auto;
  background: rgba(255, 255, 255, 0.95);
  border-radius: 20px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  padding: 30px;
  backdrop-filter: blur(8px);
}

.main-content {
  padding: 0 10px;
}

.operation-card {
  min-height: 700px;
  border-radius: 8px;
  border: none;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.05);
}

.section-title {
  font-size: 16px;
  font-weight: bold;
  display: flex;
  align-items: center;
  gap: 8px;
  color: #303133;
}

.steps-wrapper {
  margin: 20px 0 30px 0;
  padding: 0 20px;
}

.component-area {
  padding: 0 10px;
}

.dynamic-section {
  margin-top: 20px;
}

/* Transitions */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

.help-content li {
  margin-bottom: 10px;
}
</style>
