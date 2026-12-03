<template>
  <div class="auth-wrapper">
    <div class="bg-decoration">
      <div class="blob blob-1"></div>
      <div class="blob blob-2"></div>
      <div class="blob blob-3"></div>
    </div>
    
    <div class="auth-container fade-in-up">
      <div class="brand-section">
        <div class="logo float-animation">
          <img src="@/assets/logo.svg" alt="智渡" class="logo-icon" />
        </div>
        <h1 class="brand-title">智渡</h1>
        <p class="brand-slogan">多智能体圆桌会议，让思维碰撞出火花</p>
      </div>
      
      <a-card :bordered="false" class="auth-card glass-card">
        <div class="auth-header">
          <div class="auth-title">创建账户</div>
          <div class="auth-subtitle">加入我们，开启智渡之旅</div>
        </div>

        <a-alert
          v-if="authStore.error"
          :message="authStore.error"
          type="error"
          show-icon
          closable
          style="margin-bottom: 24px"
          @close="authStore.error = null"
        />

        <a-form
          layout="vertical"
          :model="formState"
          @finish="onFinish"
          hide-required-mark
          class="auth-form"
        >
          <a-form-item
            name="username"
            :rules="[{ required: true, message: '请输入用户名' }]"
          >
            <a-input
              v-model:value="formState.username"
              size="large"
              placeholder="设置用户名"
              class="custom-input"
            >
              <template #prefix>
                <user-outlined class="input-icon" />
              </template>
            </a-input>
          </a-form-item>

          <a-form-item
            name="password"
            :rules="[{ required: true, message: '请输入密码' }]"
          >
            <a-input-password
              v-model:value="formState.password"
              size="large"
              placeholder="设置密码"
              class="custom-input"
            >
              <template #prefix>
                <lock-outlined class="input-icon" />
              </template>
            </a-input-password>
          </a-form-item>

          <a-form-item
            name="confirmPassword"
            :rules="[
              { required: true, message: '请确认密码' },
              { validator: validateConfirmPassword }
            ]"
          >
            <a-input-password
              v-model:value="formState.confirmPassword"
              size="large"
              placeholder="再次输入密码"
              class="custom-input"
            >
              <template #prefix>
                <lock-outlined class="input-icon" />
              </template>
            </a-input-password>
          </a-form-item>

          <a-form-item>
            <a-button
              type="primary"
              html-type="submit"
              size="large"
              block
              :loading="authStore.loading"
              class="submit-btn"
            >
              <span v-if="!authStore.loading">🎉 立即注册</span>
              <span v-else>注册中...</span>
            </a-button>
          </a-form-item>

          <div class="auth-footer">
            <span>已有账号？</span>
            <router-link to="/auth/login" class="link-btn">
              立即登录 →
            </router-link>
          </div>
        </a-form>
      </a-card>
      
      <div class="disclaimer">
        <div class="disclaimer-content">
          <warning-outlined class="warning-icon" />
          <p>
            本系统生成的 AI 角色发言可能包含错误、误导性信息或虚构内容，不代表真实人物观点。
            本平台内容仅供学术研究与娱乐演示，请勿作为专业建议。
          </p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { reactive } from 'vue'
import { useAuthStore } from '@/stores/auth'
import { UserOutlined, LockOutlined, WarningOutlined } from '@ant-design/icons-vue'
import type { Rule } from 'ant-design-vue/es/form'

const authStore = useAuthStore()
const formState = reactive({
  username: '',
  password: '',
  confirmPassword: ''
})

const validateConfirmPassword = async (_rule: Rule, value: string) => {
  if (value !== formState.password) {
    return Promise.reject('两次输入的密码不一致')
  }
  return Promise.resolve()
}

const onFinish = async (values: any) => {
  await authStore.register(values)
}
</script>

<style scoped>
.auth-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
  min-height: calc(100vh - 28px);
  position: relative;
  overflow: hidden;
  padding: 24px;
}

.bg-decoration {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
  z-index: 0;
}

.blob {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.6;
}

.blob-1 {
  width: 400px;
  height: 400px;
  background: #3bb36b;
  top: -100px;
  left: -100px;
  animation: float 8s ease-in-out infinite;
}

.blob-2 {
  width: 300px;
  height: 300px;
  background: #3bb36b;
  bottom: -50px;
  right: -50px;
  animation: float 10s ease-in-out infinite reverse;
}

.blob-3 {
  width: 250px;
  height: 250px;
  background: #2fa15c;
  top: 50%;
  right: 10%;
  animation: float 12s ease-in-out infinite;
}

.auth-container {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 460px;
}

.brand-section {
  text-align: center;
  margin-bottom: 32px;
}

.logo {
  width: 80px;
  height: 80px;
  background: #3bb36b;
  border-radius: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 20px;
  box-shadow: 0 10px 40px rgba(59, 179, 107, 0.4);
}

.logo-icon {
  width: 80px;
  height: 80px;
  object-fit: contain;
  border-radius: 20px;
}

.brand-title {
  font-size: 32px;
  font-weight: 700;
  color: #3bb36b;
  margin: 0 0 8px;
}

.brand-slogan {
  font-size: 14px;
  color: #666;
  margin: 0;
}

.auth-card {
  width: 100%;
  border-radius: 20px;
  padding: 32px;
}

.auth-header {
  text-align: center;
  margin-bottom: 32px;
}

.auth-title {
  font-size: 24px;
  color: #1a1d1e;
  font-weight: 700;
  margin-bottom: 8px;
}

.auth-subtitle {
  font-size: 14px;
  color: #787f84;
}

.auth-form {
  margin-bottom: 0;
}

.custom-input {
  border-radius: 12px;
}

.custom-input :deep(.ant-input) {
  border-radius: 12px;
  height: 48px;
  font-size: 15px;
}

.input-icon {
  color: #3bb36b;
  font-size: 18px;
}

.submit-btn {
  height: 50px;
  font-size: 16px;
  font-weight: 600;
  margin-top: 8px;
  border-radius: 12px;
  background: #3bb36b;
  border: none;
  box-shadow: 0 4px 15px rgba(59, 179, 107, 0.4);
  transition: all 0.3s ease;
}

.submit-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(59, 179, 107, 0.5);
}

.submit-btn:active {
  transform: translateY(0);
}

.auth-footer {
  text-align: center;
  font-size: 14px;
  margin-top: 24px;
  color: #666;
}

.link-btn {
  color: #3bb36b;
  font-weight: 600;
  margin-left: 6px;
  text-decoration: none;
  transition: all 0.3s ease;
}

.link-btn:hover {
  color: #2fa15c;
  text-decoration: none;
}

.disclaimer {
  margin-top: 24px;
}

.disclaimer-content {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(10px);
  border-radius: 12px;
  padding: 16px 20px;
  display: flex;
  gap: 12px;
  align-items: flex-start;
}

.warning-icon {
  color: #faad14;
  font-size: 18px;
  flex-shrink: 0;
  margin-top: 2px;
}

.disclaimer-content p {
  margin: 0;
  font-size: 12px;
  color: #666;
  line-height: 1.6;
}

@media (max-width: 576px) {
  .auth-wrapper {
    padding: 16px;
  }
  
  .auth-card {
    padding: 24px;
  }
  
  .brand-title {
    font-size: 28px;
  }
  
  .blob {
    display: none;
  }
}
</style>
