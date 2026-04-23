<template>
  <div class="advantages fade-in-up">
    <h2>个人优势</h2>
    <ul>
      <li>7年Java Web后端开发经验，长期专注后台管理系统、接口开发与第三方对接，编码规范、逻辑严谨，具备独立项目开发能力。</li>
      <li>深耕金融领域，拥有银行、海外小额贷款、普惠金融多场景经验，熟悉多租户、支付对接、高安全后台系统开发及金融合规要求。</li>
      <li>紧跟技术趋势，熟练掌握Spring AI Alibaba、LangChain4j等AI技术，能独立开发AI+金融应用，实现RAG、AI Agent落地，完成Java+AI转型。</li>
      <li>具备扎实的系统设计、数据库优化、高并发处理能力，熟悉Docker、微服务架构，能高效推进项目从需求到上线全流程落地。</li>
      <li>稳定性高，计划在石家庄长期发展，求职意向明确；沟通协作能力强，抗压性好，适应驻场/远程协作模式。</li>
    </ul>
  </div>
</template>

<script setup lang="ts">
</script>

<style scoped>
.advantages {
  padding: 20px;
  background: white;
  border-radius: 10px;
  margin-bottom: 20px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.8s ease-out;
}

.advantages.animate {
  opacity: 1;
  transform: translateY(0);
}

h2 {
  text-align: center;
  margin-bottom: 20px;
}

ul {
  list-style-type: disc;
  padding-left: 20px;
}

li {
  margin-bottom: 10px;
  line-height: 1.6;
}
</style>