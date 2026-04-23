<template>
  <div class="banner fade-in-up">
    <h1>左玉礼</h1>
    <p class="qualification">JavaWeb开发工程师</p>
    <div class="info-grid">
      <div class="info-item"><strong>手机：</strong>18232351307</div>
      <div class="info-item"><strong>邮箱：</strong>zuoyuli996@sina.com</div>
      <div class="info-item"><strong>现居：</strong>石家庄</div>
      <div class="info-item"><strong>年龄：</strong>29</div>
      <div class="info-item full-width"><strong>求职意向：</strong>JavaWeb开发工程师</div>
    </div>
    <p class="intro" ref="introEl"></p>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

const introEl = ref<HTMLElement>()

const introText = '7年Java Web后端开发经验，专注后台管理系统、接口开发与第三方对接，具备独立项目开发能力。'

onMounted(() => {
  if (introEl.value) {
    typewriter(introEl.value, introText)
  }
})

function typewriter(el: HTMLElement, text: string) {
  let i = 0
  const timer = setInterval(() => {
    el.textContent += text[i]
    i++
    if (i >= text.length) clearInterval(timer)
  }, 100)
}
</script>

<style scoped>
.banner {
  text-align: center;
  padding: 50px 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-radius: 10px;
  margin-bottom: 20px;
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.8s ease-out;
}

.banner.animate {
  opacity: 1;
  transform: translateY(0);
}

.info-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin: 20px 0;
  font-size: 0.9em;
}

.info-item {
  padding: 5px 0;
}

.full-width {
  grid-column: span 2;
}

@media (max-width: 768px) {
  h1 {
    font-size: 1.8em;
  }
  .qualification {
    font-size: 1em;
  }
  .intro {
    font-size: 0.9em;
  }
}
</style>