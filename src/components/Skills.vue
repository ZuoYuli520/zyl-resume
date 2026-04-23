<template>
  <div class="skills fade-in-up">
    <h2>专业技能</h2>
    <p class="skills-summary">覆盖后端核心开发、全栈开发能力、数据库与缓存架构、中间件分布式技术，以及系统设计与工程化实践。</p>
    <div ref="chartEl" class="chart"></div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import * as echarts from 'echarts'

const chartEl = ref<HTMLDivElement | null>(null)
let chart: echarts.ECharts | null = null

const option: echarts.EChartsOption = {
  radar: {
    indicator: [
      { name: 'Java', max: 100 },
      { name: 'Spring', max: 100 },
      { name: 'Vue.js', max: 100 },
      { name: 'MySQL', max: 100 },
      { name: 'Redis', max: 100 },
      { name: 'Linux', max: 100 }
    ],
    splitNumber: 4,
    axisName: {
      color: '#333'
    },
    splitLine: {
      lineStyle: {
        color: ['#e0e6ff', '#e9eef7', '#f3f5fb', '#fafbfe']
      }
    }
  },
  series: [{
    type: 'radar',
    data: [{
      value: [90, 85, 80, 88, 82, 75],
      name: '技能水平',
      areaStyle: {
        color: 'rgba(102, 126, 234, 0.25)'
      },
      lineStyle: {
        color: '#667eea'
      },
      itemStyle: {
        color: '#667eea'
      }
    }]
  }]
}

const resizeHandler = () => {
  chart?.resize()
}

onMounted(() => {
  if (chartEl.value) {
    chart = echarts.init(chartEl.value)
    chart.setOption(option)
    window.addEventListener('resize', resizeHandler)
  }
})

onUnmounted(() => {
  window.removeEventListener('resize', resizeHandler)
  chart?.dispose()
})
</script>

<style scoped>
.skills {
  padding: 20px;
  background: white;
  border-radius: 10px;
  margin-bottom: 20px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.8s ease-out;
}

.skills.animate {
  opacity: 1;
  transform: translateY(0);
}

h2 {
  text-align: center;
  margin-bottom: 10px;
}

.skills-summary {
  text-align: center;
  color: #555;
  margin-bottom: 20px;
  line-height: 1.6;
}

.chart {
  height: 400px;
}

@media (max-width: 768px) {
  .chart {
    height: 250px;
  }
}
</style>