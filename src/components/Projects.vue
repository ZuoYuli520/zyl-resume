<template>
  <div class="projects fade-in-up">
    <h2>项目经验</h2>
    <div class="project">
      <h3>海外小额贷款后台管理系统</h3>
      <p class="company">石家庄锋远信息科技有限公司 | 2022.05 – 2026.03 | 4年</p>
      <p class="desc">海外小额信贷业务管理平台，支撑多前端马甲包独立运营，实现订单、用户、额度、借款、风控、放款还款等核心功能，满足多地区、多渠道业务差异化需求。</p>
      <p class="responsibilities">负责内容：<br>• 负责小贷核心业务接口开发，覆盖用户、额度、借款、审批、还款、账务等全模块。<br>• 设计多租户与渠道隔离方案，实现多个前端马甲包数据、规则、运营独立。<br>• 设计MySQL业务表结构，优化索引与慢SQL，提升大数据量查询性能。<br>• 集成Redis实现缓存、防重复提交、接口限流，保障系统高可用；与前端联调接口，编写接口文档，参与测试上线与问题修复。<br>• 负责风控规则配置、业务流程迭代及线上问题快速定位解决。</p>
      <p class="tech">技术栈：Java、Spring Boot、MyBatis-Plus、MySQL、Redis、Git、Maven、Linux</p>
    </div>
    <div class="project">
      <h3>银行信用卡中心客服后台管理系统</h3>
      <p class="company">北京博纳通科技有限公司 | 2019.04 – 2022.04 | 3年</p>
      <p class="desc">银行信用卡中心内部核心管理平台，包含用户权限、账户管理、资金清算、交易对账、风控审核等模块，采用前后端分离架构，保障金融业务安全、稳定、合规运行。</p>
      <p class="responsibilities">负责内容：<br>• 参与需求分析、数据库设计、接口开发与联调，负责核心业务模块后端接口编写。<br>• 基于Spring Boot + MyBatis-Plus实现用户认证、权限控制、交易数据处理等功能；设计实现RBAC权限体系，支持角色、菜单、按钮级精细化管控。<br>• 使用Redis缓存热点数据，优化查询效率，解决高并发下接口响应慢问题；负责交易对账、资金清算逻辑开发，保证数据一致性。<br>• 参与系统优化、线上问题排查、版本迭代与生产环境稳定维护。</p>
      <p class="tech">技术栈：Java、Spring Boot、MyBatis-Plus、MySQL、Redis、Maven、Git、Linux</p>
    </div>
  </div>
</template>

<script setup lang="ts">
</script>

<style scoped>
.projects {
  padding: 20px;
  background: white;
  border-radius: 10px;
  margin-bottom: 20px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.8s ease-out;
}

.projects.animate {
  opacity: 1;
  transform: translateY(0);
}

h2 {
  text-align: center;
  margin-bottom: 20px;
}

.project {
  margin-bottom: 30px;
  padding: 20px;
  background: #f9f9f9;
  border-radius: 8px;
}

h3 {
  color: #667eea;
  margin-bottom: 5px;
}

.company {
  font-size: 0.9em;
  color: #666;
  margin-bottom: 10px;
}

.desc {
  margin: 10px 0;
  line-height: 1.6;
}

.responsibilities {
  margin: 10px 0;
  line-height: 1.6;
}

.tech {
  margin: 10px 0;
  font-style: italic;
  color: #666;
}
</style>