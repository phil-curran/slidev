<template>
  <canvas ref="canvas" class="particles-canvas"></canvas>
</template>

<script>
import { ref, onMounted, onBeforeUnmount } from 'vue'

export default {
  setup() {
    const canvas = ref(null)
    let ctx = null
    let particles = []
    let animationId = null

    const createParticles = (count, width, height) => {
      const arr = []
      for (let i = 0; i < count; i++) {
        arr.push({
          x: Math.random() * width,
          y: Math.random() * height,
          vx: (Math.random() - 0.5) * 1.2,
          vy: (Math.random() - 0.5) * 1.2,
          size: 2 + Math.random() * 2,
        })
      }
      return arr
    }

    const draw = () => {
      const w = canvas.value.width
      const h = canvas.value.height
      ctx.clearRect(0, 0, w, h)

      for (let p of particles) {
        p.x += p.vx
        p.y += p.vy

        if (p.x < 0 || p.x > w) p.vx *= -1
        if (p.y < 0 || p.y > h) p.vy *= -1

        ctx.beginPath()
        ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2)
        ctx.fillStyle = '#29b5e8ff'
        ctx.fill()
      }

      // draw connecting lines
      for (let i = 0; i < particles.length; i++) {
        for (let j = i + 1; j < particles.length; j++) {
          const dx = particles[i].x - particles[j].x
          const dy = particles[i].y - particles[j].y
          const dist = Math.sqrt(dx * dx + dy * dy)
          if (dist < 120) {
            ctx.beginPath()
            ctx.strokeStyle = `rgba(29, 181, 232, ${1 - dist / 120})`
            ctx.lineWidth = 0.5
            ctx.moveTo(particles[i].x, particles[i].y)
            ctx.lineTo(particles[j].x, particles[j].y)
            ctx.stroke()
          }
        }
      }

      animationId = requestAnimationFrame(draw)
    }

    const resizeCanvas = () => {
      canvas.value.width = window.innerWidth
      canvas.value.height = window.innerHeight
    }

    onMounted(() => {
      ctx = canvas.value.getContext('2d')
      resizeCanvas()
      particles = createParticles(500, canvas.value.width, canvas.value.height)
      window.addEventListener('resize', resizeCanvas)
      draw()
    })

    onBeforeUnmount(() => {
      cancelAnimationFrame(animationId)
      window.removeEventListener('resize', resizeCanvas)
    })

    return { canvas }
  },
}
</script>

<style scoped>
.particles-canvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5); /* semi-transparent black */
  z-index: 0;
}
</style>
