<template>
  <footer class="site-filing-footer">
    <span class="filing-copy">&copy; 2026 智渡・多智能体圆桌论坛</span>
    <span class="filing-divider">|</span>
    <a
      class="filing-link"
      href="https://beian.miit.gov.cn/"
      target="_blank"
      rel="noopener noreferrer"
    >辽ICP备2025070117号-1</a>
  </footer>
</template>

<script setup lang="ts">
// 工信部备案号：按要求常驻悬挂在页面底部，点击跳转工信部备案管理系统。
</script>

<style scoped>
.site-filing-footer {
  position: fixed;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 900;
  height: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(255, 255, 255, 0.86);
  border-top: 1px solid rgba(148, 163, 184, 0.18);
  backdrop-filter: blur(6px);
  -webkit-backdrop-filter: blur(6px);
}

.filing-copy {
  font-size: 12px;
  line-height: 28px;
  color: #64748b;
  letter-spacing: 0.2px;
}

.filing-divider {
  margin: 0 8px;
  font-size: 12px;
  color: #cbd5e1;
}

.filing-link {
  font-size: 12px;
  line-height: 28px;
  color: #64748b;
  text-decoration: none;
  letter-spacing: 0.2px;
  transition: color 0.2s ease;
}

.filing-link:hover {
  color: #3bb36b;
  text-decoration: none;
}
</style>
