<template>
  <div class="timer-wrapper bg-image">
    <svg class="circle-timer" viewBox="0 0 100 100">
      <circle class="bg" cx="50" cy="50" r="45" />
      <circle
        class="progress"
        :stroke-dasharray="circumference"
        :stroke-dashoffset="dashOffset"
        cx="50"
        cy="50"
        r="45"
      />
    </svg>

    <div class="timer-text">
      <div class="time">{{ formattedTime }}</div>
      <div class="controls">
        <button @click="togglePlay" class="btn">{{ isRunning ? '⏸️' : '▶️' }}</button>
        <button @click="stopTimer" class="btn">⏹️</button>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onBeforeUnmount } from 'vue'

export default {
  setup() {
    const totalTime = 1 * 60 // change to 5 * 60 for 5 minutes
    const remaining = ref(totalTime)
    const isRunning = ref(false)
    const intervalId = ref(null)
    const radius = 45
    const circumference = 2 * Math.PI * radius

    const dashOffset = computed(() => {
      const progress = remaining.value / totalTime
      return circumference * (1 - progress)
    })

    const formattedTime = computed(() => {
      const m = Math.floor(remaining.value / 60)
      const s = remaining.value % 60
      return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`
    })

    const tick = () => {
      if (remaining.value > 0) remaining.value--
      else stopTimer()
    }

    const startTimer = () => {
      if (!isRunning.value) {
        isRunning.value = true
        intervalId.value = setInterval(tick, 1000)
      }
    }

    const pauseTimer = () => {
      isRunning.value = false
      clearInterval(intervalId.value)
    }

    const stopTimer = () => {
      pauseTimer()
      remaining.value = totalTime
    }

    const togglePlay = () => {
      isRunning.value ? pauseTimer() : startTimer()
    }

    onBeforeUnmount(() => clearInterval(intervalId.value))

    return {
      formattedTime,
      isRunning,
      togglePlay,
      stopTimer,
      circumference,
      dashOffset,
    }
  },
}
</script>

<style scoped>
.timer-wrapper {
  position: relative;
  width: 500px;
  height: 500px;
  margin: auto;
  border-radius: 50%;
  overflow: hidden;
  background: none; /* transparent container */
}
/* ✅ PNG background here */
.bg-image {
  background-image: url('/assets/snowflake_screen.png'); /* adjust path */
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
border-radius: 50%;
  mask-image: radial-gradient(circle, white 99%, transparent 100%);
  -webkit-mask-image: radial-gradient(circle, white 99%, transparent 100%);
}

.circle-timer {
  width: 100%;
  height: 100%;
  transform: rotate(-90deg);
}

.bg {
  fill: none;
  stroke: rgba(255, 255, 255, 0.2);
  stroke-width: 8;
}

.progress {
  fill: none;
  stroke: #00baff;
  stroke-width: 8;
  stroke-linecap: round;
  transition: stroke-dashoffset 1s linear;
}

.timer-text {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: white;
  font-family: monospace;
  text-shadow: 0 0 8px rgba(0, 0, 0, 0.6);
}

.time {
  font-size: 2rem;
  font-weight: bold;
  margin-bottom: 1rem;
}

.controls {
  display: flex;
  gap: 0.5rem;
}

.btn {
  background: rgba(255, 255, 255, 0.15);
  border: none;
  color: orange;
  font-size: 1.2rem;
  padding: 0.4rem 0.8rem;
  border-radius: 8px;
  cursor: pointer;
}

.btn:hover {
  background: rgba(255, 255, 255, 0.3);
}
</style>
