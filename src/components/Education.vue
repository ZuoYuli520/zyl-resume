<template>
  <div class="education fade-in-up">
    <h2>教育背景</h2>
    <div class="edu-item">
      <h3>燕山大学 | 本科 | 2016.09 - 2019.06</h3>
      <p>主修课程：数据结构、计算机网络、操作系统、数据库原理</p>
    </div>
  </div>
</template>

<script setup lang="ts">
</script>

<style scoped>
.education {
  padding: 20px;
  background: white;
  border-radius: 10px;
  margin-bottom: 20px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.8s ease-out;
}

.education.animate {
  opacity: 1;
  transform: translateY(0);
}

h2 {
  text-align: center;
  margin-bottom: 20px;
}

.edu-item {
  margin-bottom: 20px;
}

h3 {
  color: #667eea;
}
</style>