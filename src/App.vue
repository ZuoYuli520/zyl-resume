<template>
  <div id="app">
    <Banner />
    <Skills />
    <Experience />
    <Projects />
    <Education />
    <Advantages />
    <Footer />
  </div>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'
import Banner from './components/Banner.vue'
import Skills from './components/Skills.vue'
import Experience from './components/Experience.vue'
import Projects from './components/Projects.vue'
import Education from './components/Education.vue'
import Advantages from './components/Advantages.vue'
import Footer from './components/Footer.vue'

onMounted(() => {
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('animate')
      }
    })
  }, { threshold: 0.1 })

  document.querySelectorAll('.fade-in-up').forEach(el => {
    observer.observe(el)
  })
})
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Arial', sans-serif;
  line-height: 1.6;
  color: #333;
  background-color: #f4f4f4;
}

#app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.fade-in-up {
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.8s ease-out;
}

.fade-in-up.animate {
  opacity: 1;
  transform: translateY(0);
}

/* Mobile responsive */
@media (max-width: 768px) {
  #app {
    padding: 10px;
  }
  h1 {
    font-size: 1.8em !important;
  }
  .qualification {
    font-size: 1em !important;
  }
  .intro {
    font-size: 0.9em !important;
  }
  .chart {
    height: 250px !important;
  }
  .experience, .projects, .footer {
    padding: 15px !important;
  }
  h2 {
    font-size: 1.2em !important;
  }
  h3 {
    font-size: 1em !important;
  }
  p {
    font-size: 0.9em !important;
  }
}
</style>