<template>
  <div style="position: relative; height: 410px; width: 40vw; border: 1px solid white; margin: 1rem; padding: 1rem;">
    <canvas ref="canvas"></canvas>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import {
  Chart,
  LineController,
  LineElement,
  PointElement,
  LinearScale,
  Title,
  CategoryScale
} from 'chart.js'

// Register required chart elements
Chart.register(LineController, LineElement, PointElement, LinearScale, Title, CategoryScale)

const canvas = ref(null)
let chart

onMounted(() => {
  chart = new Chart(canvas.value, {
    type: 'line',
    data: {
      labels: ['Jan', 'Feb', 'Mar', 'Apr', 'May'],
      datasets: [
        {
          label: 'Visitors',
          data: [30, 60, 40, 80, 55],
          borderColor: '#3b82f6',
          backgroundColor: 'rgba(59,130,246,0.3)',
          tension: 0.3,
        },
      ],
    },
    options: {
      responsive: true,
      animations: {
        tension: {
          duration: 2000,
          easing: 'linear',
          from: 1,
          to: 0,
          loop: true
        }
      },
      plugins: {
        title: {
          display: true,
          text: 'Traffic Over Time',
        },
        tooltip: {
          enabled: true,
        },
      },
    },
  })
})

onBeforeUnmount(() => {
  if (chart) chart.destroy()
})
</script>
