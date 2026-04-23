<template>
  <div class="footer fade-in-up">
    <h2>AI开发备案</h2>
    <p>使用AI模型：豆包</p>
    <p>本次开发结构化Prompt原文：</p>
    <p>1. 你是前端工程化开发助手，请基于 Vue3 + Vite 完整生成一套可直接运行的个人动态简历网页项目，完整创建全部文件夹目录、配置文件、vue组件、样式、依赖配置，代码开箱即用无报错。项目硬性要求：1. 技术栈：Vue3 setup语法糖、Vite、Element Plus、ECharts 2. 必须包含至少2个动态效果：① 首页个人简介打字机动画 ② 技术能力ECharts雷达图 额外增加：所有模块滚动渐入入场动画 3. 全页面完美适配移动端，手机端排版不乱、自适应布局 4. 页面模块结构固定：个人信息Banner、技术能力雷达图、工作经历、项目经验、AI开发备案页尾 5. 简历人物信息固定：姓名：左玉礼 资质：7年Java全栈开发工程师 工作经历：石家庄锋远信息科技有限公司 2022.05-2026.03 后端开发 业务方向：海外小额信贷系统、支付中间件、短信网关、SpringCloud微服务、MySQL优化、Redis缓存、Linux部署运维 6. 页尾必须添加AI备案信息：使用AI模型：豆包 附带2条本次开发结构化Prompt原文 7. 代码结构规范，样式简约美观，自带全局CSS美化，无冗余代码 8. 提供完整package.json依赖、index.html、vite.config.js、main.js、App.vue以及components下所有组件文件 9. 生成完成后，给出运行命令：npm install、npm run dev 10. 项目支持后续打包build、Vercel公网部署</p>
    <p>2. 基于你刚刚生成的Vue3动态简历项目，做全量优化：1. 修复ECharts雷达图渲染异常、自适应大小问题 2. 统一所有动画时序、缓动效果，优化页面美观度 3. 彻底完善移动端响应式适配，修复手机端字体、间距错乱 4. 完善页尾AI备案模块，完整写入Prompt原文内容 5. 给出完整打包、GitHub上传、Vercel一键部署上线全流程步骤 6. 保证项目npm install安装依赖后，npm run dev可直接正常启动运行无报错</p>
  </div>
</template>

<script setup lang="ts">
</script>

<style scoped>
.footer {
  padding: 20px;
  background: white;
  border-radius: 10px;
  margin-bottom: 20px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  text-align: center;
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.8s ease-out;
}

.footer.animate {
  opacity: 1;
  transform: translateY(0);
}

h2 {
  margin-bottom: 20px;
}

p {
  margin-bottom: 10px;
}
</style>