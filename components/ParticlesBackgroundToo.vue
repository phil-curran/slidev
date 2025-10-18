<template>
  <canvas ref="canvas" class="particles-canvas-too"></canvas>
</template>

<script>
import { ref, onMounted, onBeforeUnmount } from 'vue'

export default {
  setup() {
    const canvas = ref(null)
    let ctx = null
    let particles = []
    let animationId = null
    let svgImage = new Image()

    svgImage.src = '/assets/snowflake_logo.svg' // ✅ your custom SVG path

    const createParticles = (count, width, height) => {
      const arr = []
      const speed = 6.0
      for (let i = 0; i < count; i++) {
        arr.push({
          x: Math.random() * width,
          y: Math.random() * height,
          vx: (Math.random() - 0.5) * speed,
          vy: (Math.random() - 0.5) * speed,
          size: 16 + Math.random() * 20, // control SVG size
        })
      }
      return arr
    }

const draw = () => {

  const w = canvas.value.width
  const h = canvas.value.height
  ctx.clearRect(0, 0, w, h)

  // move + draw each particle
  for (let p of particles) {
    p.x += p.vx
    p.y += p.vy

    if (p.x < 0 || p.x > w) p.vx *= -1
    if (p.y < 0 || p.y > h) p.vy *= -1

    if (svgImage.complete) {
      ctx.drawImage(svgImage, p.x, p.y, p.size, p.size)
    }
  }

  // ✨ draw connecting lines between nearby particles
  for (let i = 0; i < particles.length; i++) {
    for (let j = i + 1; j < particles.length; j++) {
      const dx = particles[i].x - particles[j].x
      const dy = particles[i].y - particles[j].y
      const dist = Math.sqrt(dx * dx + dy * dy)
      if (dist < 120) { // connect if within 120px
        ctx.beginPath()
        ctx.strokeStyle = `rgba(29, 181, 232, 1)`
        ctx.lineWidth = 1
        ctx.moveTo(particles[i].x + particles[i].size / 2, particles[i].y + particles[i].size / 2)
        ctx.lineTo(particles[j].x + particles[j].size / 2, particles[j].y + particles[j].size / 2)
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
      particles = createParticles(300, canvas.value.width, canvas.value.height)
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
.particles-canvas-too {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5); /* semi-transparent black */
  z-index: 0;
}
</style>
