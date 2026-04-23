<template>
  <div class="experience fade-in-up">
    <h2>工作经历</h2>
    <div class="job">
      <h3>石家庄锋远信息科技有限公司 | Java后台开发工程师 | 2022.05 - 2026.03</h3>
      <p class="desc">负责海外小额信贷业务后台管理系统的后端开发与维护，对接多个前端马甲包，支撑多渠道、多场景信贷业务独立运营，参与项目全流程，保障业务稳定运行。</p>
      <p class="details">主要工作内容：<br>• 负责海外小贷后台核心模块接口开发，涵盖用户、额度、借款审批、还款流程、账务记录、风控规则配置等。<br>• 通过配置化、多租户、渠道隔离设计，支撑多前端马甲包数据、权限、业务规则差异化运营。<br>• 使用Spring Boot + MyBatis-Plus开发后端接口，对接前端联调，保证接口高可用、高稳定；参与MySQL表结构设计，优化慢查询与索引，提升大批量数据查询效率。<br>• 使用Redis实现缓存、限流、防重复提交，保障高并发场景系统稳定；负责接口文档编写、版本迭代、问题排查，配合测试与前端完成上线发布。<br>• 参与业务规则配置、风控策略调整，支撑海外多地区小贷业务合规运营。</p>
      <p class="tech">技术栈：Java、Spring Boot、MyBatis-Plus、MySQL、Redis、Maven、Git、Linux</p>
    </div>
    <div class="job">
      <h3>北京博纳通科技有限公司 | Java后台开发工程师 | 2019.04 - 2022.04</h3>
      <p class="desc">行业标签：金融科技（银行系统） | 技术栈：Java、Spring Boot、MyBatis-Plus、MySQL、Redis、Vue</p>
      <p class="details">项目概况：负责银行核心业务系统Web后台管理模块开发，涉及账户资金清算、客户信息管理、风控审核等关键流程，参与系统全生命周期，负责高并发数据处理与系统稳定性保障。</p>
      <p class="details">主要职责与业绩：<br>1. 核心业务模块开发：独立负责银行账户资金清算系统后台接口开发，实现交易数据实时入库、异步对账及异常重试机制，保障日均5W+交易数据准确高效处理。<br>2. 数据权限与风控控制：设计实现基于RBAC模型的精细化权限管理系统，结合银行合规要求，完成角色数据隔离与操作日志审计，降低内部操作风险。<br>3. 数据库性能优化：通过SQL索引优化、Sharding-JDBC分表分库及Redis缓存热点数据，将核心查询接口响应时间从500ms优化至100ms以内，提升柜员操作体验。<br>4. 版本迭代与运维：负责银行内网版本发布与线上问题排查，制定数据库变更脚本规范，保障系统3年稳定运行，零重大生产事故。</p>
    </div>
  </div>
</template>

<script setup lang="ts">
</script>

<style scoped>
.experience {
  padding: 20px;
  background: white;
  border-radius: 10px;
  margin-bottom: 20px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.8s ease-out;
}

.experience.animate {
  opacity: 1;
  transform: translateY(0);
}

h2 {
  text-align: center;
  margin-bottom: 20px;
}

.job {
  margin-bottom: 30px;
  padding: 20px;
  background: #f9f9f9;
  border-radius: 8px;
}

h3 {
  color: #667eea;
  margin-bottom: 10px;
}

.desc {
  margin: 10px 0;
  font-weight: bold;
}

.details {
  margin: 10px 0;
  line-height: 1.6;
}

.tech {
  margin: 10px 0;
  font-style: italic;
  color: #666;
}
</style>