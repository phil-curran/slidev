---
# try also 'default' to start simple
theme: default
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://cover.sli.dev
# some information about your slides (markdown enabled)
addons:
  - tldraw
title: Welcome to Slidev
info: |
  ## Slidev Starter Template
  Presentation slides for developers.

  Learn more at [Sli.dev](https://sli.dev)
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: fade
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
---

# Welcome to Slidev

Presentation slides for developers

<div @click="$slidev.nav.next" class="mt-12 py-1" hover:bg="white op-10">
  Press Space for next page <carbon:arrow-right />
</div>

<div class="abs-br m-6 text-xl">
  <button @click="$slidev.nav.openInEditor()" title="Open in Editor" class="slidev-icon-btn">
    <carbon:edit />
  </button>
  <a href="https://github.com/slidevjs/slidev" target="_blank" class="slidev-icon-btn">
    <carbon:logo-github />
  </a>
</div>

<!--
The last comment block of each slide will be treated as slide notes. It will be visible and editable in Presenter Mode along with the slide. [Read more in the docs](https://sli.dev/guide/syntax.html#notes)
-->

---
transition: fade-out
---

# What is Slidev?

Slidev is a slides maker and presenter designed for developers, consist of the following features

- 📝 **Text-based** - focus on the content with Markdown, and then style them later
- 🎨 **Themable** - themes can be shared and re-used as npm packages
- 🧑‍💻 **Developer Friendly** - code highlighting, live coding with autocompletion
- 🤹 **Interactive** - embed Vue components to enhance your expressions
- 🎥 **Recording** - built-in recording and camera view
- 📤 **Portable** - export to PDF, PPTX, PNGs, or even a hostable SPA
- 🛠 **Hackable** - virtually anything that's possible on a webpage is possible in Slidev
<br>
<br>

Read more about [Why Slidev?](https://sli.dev/guide/why)

<!--
You can have `style` tag in markdown to override the style for the current page.
Learn more: https://sli.dev/features/slide-scope-style
-->

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}
</style>


---

# CSS GRID LAYOUTS

<style>
 .grid-layout {
  display: grid;
  grid-template-rows: repeat(3, 1fr);
  grid-template-columns: repeat(3, 1fr);
  text-align: center;
  gap: 1rem;
  border: 1px solid white;
  padding: 1rem;
  height: 85%;
  /* height: fit-content;
  aspect-ratio: 16 / 9; */
  align-content: center;
  justify-content: center;
  align-self: stretch;
  /* width: 100%; */
  .one, .two, .three {
    align-content: center;
    border-radius: 4px;
  }
  .one {
    grid-column: 1 / 2;
    grid-row: 1 / 2;
    background: red;
  }
  .two {
    grid-column: 2 / 3;
    grid-row: 2 / 3;
    background: blue;
  }
  .three {
    grid-column: 3 / 4;
    grid-row: 3 / 4;
    background: yellow;
  }
 }

 /* 🔥 Keyframes: zoom from 0% to 100% */
@keyframes zoomIn {
  0% {
    opacity: 0;
    transform: scale(0);
  }
  100% {
    opacity: 1;
    transform: scale(1);
  }
}

/* 🎬 Animation class */
.zoom-in {
  animation: zoomIn 2s cubic-bezier(0.25, 1, 0.5, 1) forwards;
}

</style>

<div class="grid-layout">
  <v-click><div class="one zoom-in">1</div></v-click>
  <v-click><div class="two zoom-in">2</div></v-click>
  <v-click><div class="three zoom-in">3</div></v-click>
</div>



---
layout: center
transition: fade
---

# Vue Animations

<button @click="show = !show">Toggle Box</button>

<transition name="fade">
  <div v-if="show" class="box"></div>
</transition>

<script setup>
import { ref } from 'vue'
const show = ref(true)
</script>

<style>
.box {
  width: 100px;
  height: 100px;
  background: red;
  border-radius: 8px;
}

/* Vue automatically applies these CSS classes during transition */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.5s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>


---
layout: center
---

# Chart.js in Slidev

<ChartExample />


---

<div class="centered">
<iframe
  src="https://www.youtube.com/embed/leo9si-1zWw"
  title="YouTube video player"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
  allowfullscreen
></iframe>
</div>

<style>
  .centered {
    display: grid;
    align-content: center;
    align-items: center;
    justify-items: center;
  }
iframe {
  aspect-ratio: 16 / 9;
  width: 98%;
  height: auto;
  border-radius: 8px;
  border: 1px solid white;
}
</style>


---

# New tldraw diagram

<tldraw class="w-200 h-140" doc="tldraw/doc-UB__YXTjHflN0j7ZUUnDP.json"></tldraw>

---
layout: default
---

<ParticlesBackground />

<div class="relative z-10 flex flex-col items-center justify-center h-full text-white">
  <h1 class="text-5xl font-bold">✨ Pure Canvas Background</h1>
  <p class="text-lg mt-4">No libraries. No dependencies. Works everywhere.</p>
</div>


---
layout: particles
---

# Slide with Particles Background

Blahblahblah.


---
layout: default
class: custom-bg-slide
---

<ParticlesBackground />

<style>
.custom-bg-slide {
  background-image: url('assets/snowflake_screen.png');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}
</style>


---
layout: particlesToo
class: custom-bg-slide
---

<ParticlesBackgroundToo />


---
layout: center
---

<CountdownTimer />

---
layout: default
---

# Links

<p><a href="http://localhost:3030/" target="_blank">public slide show: 👉🏻 http://localhost:3030/</a></p>
<p><a href="http://localhost:3030/presenter/" target="_blank">presenter mode: 👉🏻  http://localhost:3030/presenter</a></p>
<p><a href="http://localhost:3030/overview/" target="_blank">public slide show: 👉🏻 http://localhost:3030/</a></p>
<p><a href="http://localhost:3030/export/" target="_blank">export slides: 👉🏻 http://localhost:3030/export/</a></p>
<p>remote control: 👉🏻 pass --remote to enable</p>
<p>hello world!</p>
