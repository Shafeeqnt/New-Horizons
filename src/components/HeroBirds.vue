<template>
  <canvas ref="canvas" class="hero-birds" aria-hidden="true"></canvas>
</template>

<script setup>
import { onMounted, onBeforeUnmount, ref } from 'vue'

/*
 * Small, realistic bird flocks drawn on canvas.
 * - Each bird lives in 3D (x, y, depth): distant birds are smaller, slower and fade into the sky haze.
 * - Natural flight: flap bursts followed by glides, body bobbing against the wing beat, gentle banking.
 */

const canvas = ref(null)

let ctx = null
let W = 0
let H = 0
let dpr = 1
let raf = 0
let last = 0
let visible = true
let io = null
let ro = null
let reduceMotion = false
const flocks = []

const NEAR = [20, 38, 35]     // deep teal-slate for close birds
const SKY = [196, 222, 226]   // hero sky haze for distant birds
const rand = (a, b) => a + Math.random() * (b - a)
const TAU = Math.PI * 2

function birdBase() {
  // base wingspan in px for a bird at depth 1 (kept small)
  return Math.max(16, Math.min(30, W / 55))
}

function makeFlock({ size, depth, delay = 0, startX = null }) {
  const dir = Math.random() < 0.7 ? 1 : -1
  const members = []
  for (let i = 0; i < size; i++) {
    const row = Math.ceil(i / 2)
    const side = i % 2 ? -1 : 1
    members.push({
      dx: -row * rand(28, 42),
      dy: side * row * rand(9, 15) + rand(-4, 4),
      dz: side * row * rand(0.02, 0.05),
      phase: rand(0, TAU),
      rate: rand(2.3, 3.0),
      amp: 1,
      flapping: true,
      timer: rand(0.6, 2.4),
      seed: rand(0, 100)
    })
  }

  const z = depth
  const spread = size * 45
  const x = startX ?? (dir > 0 ? -spread * z - 40 : W + spread * z + 40)

  return {
    x,
    y: rand(H * 0.1, H * 0.38),
    z,
    dir,
    vx: rand(42, 62),
    vy: rand(-5, 3),
    vz: rand(-0.012, 0.012),
    delay,
    t: rand(0, 100),
    members
  }
}

function resetFlock(f, size, depth) {
  Object.assign(f, makeFlock({ size, depth, delay: rand(2, 7) }))
}

function init() {
  flocks.length = 0
  const small = W < 640
  flocks.push(
    Object.assign(makeFlock({ size: small ? 3 : 5, depth: rand(0.8, 1.0), startX: W * 0.18 }), { size: small ? 3 : 5, depthRange: [0.75, 1.05] }),
    Object.assign(makeFlock({ size: 2, depth: rand(0.45, 0.6), delay: 3 }), { size: 2, depthRange: [0.42, 0.62] })
  )
  if (!small) {
    flocks.push(Object.assign(makeFlock({ size: 1, depth: 0.38, delay: 9 }), { size: 1, depthRange: [0.35, 0.45] }))
  }
}

function resize() {
  const el = canvas.value
  if (!el) return
  const r = el.getBoundingClientRect()
  dpr = Math.min(window.devicePixelRatio || 1, 2)
  W = r.width
  H = r.height
  el.width = Math.round(W * dpr)
  el.height = Math.round(H * dpr)
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0)
  if (!flocks.length) init()
}

function drawBird(x, y, s, f, roll, dir, color, alpha) {
  // f: wing position, +1 = wings fully up, -1 = fully down
  const tipY = -f * s * 0.42
  const elbowY = -f * s * 0.16
  const span = s * (0.5 - 0.07 * Math.abs(f)) // slight foreshortening at the stroke extremes

  ctx.save()
  ctx.translate(x, y + f * s * 0.035) // body moves opposite the wing beat
  ctx.rotate(roll)
  ctx.globalAlpha = alpha
  ctx.fillStyle = color

  for (const side of [-1, 1]) {
    ctx.beginPath()
    ctx.moveTo(0, -s * 0.02)
    ctx.quadraticCurveTo(side * s * 0.13, elbowY - s * 0.07, side * s * 0.24, elbowY - s * 0.02)
    ctx.quadraticCurveTo(side * span * 0.8, (elbowY + tipY) / 2 - s * 0.035, side * span, tipY)
    ctx.quadraticCurveTo(side * span * 0.7, (elbowY + tipY) / 2 + s * 0.05, side * s * 0.22, elbowY + s * 0.06)
    ctx.quadraticCurveTo(side * s * 0.1, elbowY * 0.5 + s * 0.07, 0, s * 0.05)
    ctx.closePath()
    ctx.fill()
  }

  // body
  ctx.beginPath()
  ctx.ellipse(0, s * 0.02, s * 0.045, s * 0.08, 0, 0, TAU)
  ctx.fill()
  // head, offset toward the flight direction
  ctx.beginPath()
  ctx.arc(dir * s * 0.03, -s * 0.05, s * 0.03, 0, TAU)
  ctx.fill()
  // tail
  ctx.beginPath()
  ctx.moveTo(-s * 0.035, s * 0.08)
  ctx.lineTo(0, s * 0.16)
  ctx.lineTo(s * 0.035, s * 0.08)
  ctx.closePath()
  ctx.fill()

  ctx.restore()
}

function step(dt) {
  const base = birdBase()

  for (const f of flocks) {
    if (f.delay > 0) {
      f.delay -= dt
      continue
    }

    f.t += dt
    f.x += f.dir * f.vx * f.z * dt
    f.y += (f.vy + Math.sin(f.t * 0.5) * 4) * dt
    f.z = Math.min(f.depthRange[1], Math.max(f.depthRange[0], f.z + f.vz * dt))

    let allGone = true

    for (const m of f.members) {
      // flap bursts then glides
      m.timer -= dt
      if (m.timer <= 0) {
        m.flapping = !m.flapping
        m.timer = m.flapping ? rand(1.2, 2.8) : rand(0.7, 1.8)
      }
      const target = m.flapping ? 1 : 0
      m.amp += (target - m.amp) * Math.min(1, dt * 3)
      m.phase += dt * m.rate * TAU * (0.35 + 0.65 * m.amp)

      // asymmetric beat: quicker downstroke, slower upstroke
      const beat = Math.sin(m.phase) * 0.85 + Math.sin(m.phase * 2) * 0.15
      const wing = m.amp * beat + (1 - m.amp) * 0.18 // glide with wings slightly raised

      const zz = f.z + m.dz
      const s = base * zz
      const x = f.x + f.dir * m.dx * zz
      const y = f.y + m.dy * zz + Math.sin(f.t * 1.3 + m.seed) * 3 * zz
      const roll = Math.sin(f.t * 0.7 + m.seed) * 0.12 + f.dir * 0.04

      // atmospheric perspective: farther = lighter, softer
      const haze = Math.min(1, Math.max(0, (1.05 - zz) / 0.7)) * 0.6
      const c = NEAR.map((v, i) => Math.round(v + (SKY[i] - v) * haze))
      const alpha = 0.92 - haze * 0.35

      if (x > -60 && x < W + 60) {
        allGone = false
        drawBird(x, y, s, wing, roll, f.dir, `rgb(${c[0]},${c[1]},${c[2]})`, alpha)
      } else if ((f.dir > 0 && x < -60) || (f.dir < 0 && x > W + 60)) {
        allGone = false // still approaching from off-screen
      }
    }

    if (allGone) resetFlock(f, f.size, rand(f.depthRange[0], f.depthRange[1]))
  }
}

function frame(now) {
  raf = requestAnimationFrame(frame)
  if (!visible) {
    last = now
    return
  }
  const dt = Math.min(0.05, (now - (last || now)) / 1000)
  last = now
  ctx.clearRect(0, 0, W, H)
  step(dt)
}

onMounted(() => {
  ctx = canvas.value.getContext('2d')
  reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches

  resize()
  ro = new ResizeObserver(resize)
  ro.observe(canvas.value)

  if (reduceMotion) {
    // a single still frame, no animation
    step(0.016)
    return
  }

  io = new IntersectionObserver(([entry]) => {
    visible = entry.isIntersecting
  })
  io.observe(canvas.value)

  raf = requestAnimationFrame(frame)
})

onBeforeUnmount(() => {
  cancelAnimationFrame(raf)
  ro?.disconnect()
  io?.disconnect()
})
</script>

<style scoped>
.hero-birds {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 1;
}
</style>
