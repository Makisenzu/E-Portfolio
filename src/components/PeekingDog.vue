<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { isAppLoading } from '@/store'

type Edge = 'top' | 'bottom' | 'left' | 'right'
type Placement = { edge: Edge; offset: number; docked: boolean }
type Spring = { x: number; v: number }
type Heart = { id: number; x: number; y: number; dx: number; dy: number; delay: number }

const EDGES: readonly Edge[] = ['top', 'bottom', 'left', 'right']
// Rotation that turns the dog's "up" direction away from the edge it peeks from.
const ANGLE: Record<Edge, number> = { bottom: 0, top: 180, left: 90, right: -90 }
const HIDE_MS = 380
const DOCKED_DEFAULT: Placement = { edge: 'top', offset: 85, docked: true }

const frameRef = ref<HTMLElement | null>(null)
const squashRef = ref<HTMLElement | null>(null)

// --- Placement state -------------------------------------------------------
const isScrolledDown = ref(false)
const heroPlacement = ref<Placement>({ edge: 'bottom', offset: 50, docked: false })
const scrolledOverride = ref<Placement | null>(null)

const target = computed<Placement>(() =>
  isScrolledDown.value ? (scrolledOverride.value ?? DOCKED_DEFAULT) : heroPlacement.value,
)
const shown = ref<Placement>({ ...target.value })
const isHidden = ref(true)
const isBusy = ref(false)
const isHovering = ref(false)
const showBubble = ref(false)
const bubbleDismissed = ref(false)
const hearts = ref<Heart[]>([])

const anchorStyle = computed(() => {
  const { edge, offset } = shown.value
  if (edge === 'bottom') return { left: `${offset}%`, top: '100%' }
  if (edge === 'top') return { left: `${offset}%`, top: '0' }
  if (edge === 'left') return { left: '0', top: `${offset}%` }
  return { left: '100%', top: `${offset}%` }
})

const frameStyle = computed(() => ({ '--angle': `${ANGLE[shown.value.edge]}deg` }))

const wait = (ms: number) => new Promise<void>((resolve) => setTimeout(resolve, ms))
const nextFrame = () => new Promise<void>((resolve) => requestAnimationFrame(() => resolve()))
const samePlacement = (a: Placement, b: Placement) =>
  a.edge === b.edge && a.offset === b.offset && a.docked === b.docked

// Hide → move while off-screen → spring back in. A newer call cancels an older one.
let relocateId = 0
const relocate = async () => {
  const id = ++relocateId
  if (!isHidden.value) {
    isHidden.value = true
    await wait(HIDE_MS)
  }
  if (id !== relocateId || isAppLoading.value) return
  shown.value = { ...target.value }
  await nextFrame()
  await nextFrame()
  if (id !== relocateId) return
  isHidden.value = false
}

watch(target, (next) => {
  if (!samePlacement(next, shown.value)) void relocate()
})

const dismissBubble = () => {
  bubbleDismissed.value = true
  showBubble.value = false
}

// --- Click: squash, burst of hearts, then reappear on another edge ----------
let heartId = 0
const spawnHearts = () => {
  const frame = frameRef.value
  if (!frame) return
  const rect = frame.getBoundingClientRect()
  const angle = (ANGLE[shown.value.edge] * Math.PI) / 180
  // Local "up" in screen space, so hearts always float away from the edge.
  const ux = Math.sin(angle)
  const uy = -Math.cos(angle)
  const cx = rect.left + rect.width / 2
  const cy = rect.top + rect.height / 2
  const burst = Array.from({ length: 5 }, (_, i): Heart => {
    const spread = (i - 2) * 22 + (Math.random() - 0.5) * 14
    const dist = 70 + Math.random() * 40
    return {
      id: ++heartId,
      x: cx,
      y: cy,
      dx: ux * dist - uy * spread,
      dy: uy * dist + ux * spread,
      delay: i * 40,
    }
  })
  hearts.value.push(...burst)
  const ids = new Set(burst.map((h) => h.id))
  setTimeout(() => {
    hearts.value = hearts.value.filter((h) => !ids.has(h.id))
  }, 1300)
}

const handleClick = async () => {
  if (!bubbleDismissed.value) dismissBubble()
  if (isBusy.value || isHidden.value) return
  isBusy.value = true

  if (!reduceMotion) {
    squashRef.value?.animate(
      [
        { transform: 'scale(1, 1)' },
        { transform: 'scale(1.14, 0.84)', offset: 0.35 },
        { transform: 'scale(0.94, 1.08)', offset: 0.7 },
        { transform: 'scale(1, 1)' },
      ],
      { duration: 340, easing: 'cubic-bezier(0.33, 1, 0.68, 1)' },
    )
    spawnHearts()
    await wait(180)
  }

  const current = shown.value.edge
  const choices = EDGES.filter((edge) => edge !== current)
  const edge = choices[Math.floor(Math.random() * choices.length)] ?? 'bottom'
  const offset = Math.round(20 + Math.random() * 60)

  if (isScrolledDown.value) scrolledOverride.value = { edge, offset, docked: true }
  else heroPlacement.value = { edge, offset, docked: false }

  await wait(HIDE_MS + 120)
  isBusy.value = false
}

const onPointerEnter = (event: PointerEvent) => {
  if (event.pointerType === 'mouse') isHovering.value = true
}
const onPointerLeave = () => {
  isHovering.value = false
}

// --- Physics loop: writes CSS variables directly, no Vue re-render ----------
const reduceMotion =
  typeof window !== 'undefined' &&
  (window.matchMedia?.('(prefers-reduced-motion: reduce)').matches ?? false)

const pointer = { x: 0, y: 0, seen: false, lastMove: 0 }
const springs = {
  lookX: { x: 0, v: 0 } as Spring,
  lookY: { x: 0, v: 0 } as Spring,
  tilt: { x: 0, v: 0 } as Spring,
  earL: { x: -20, v: 0 } as Spring,
  earR: { x: 20, v: 0 } as Spring,
  lift: { x: 0, v: 0 } as Spring,
}

const step = (s: Spring, goal: number, stiffness: number, damping: number, dt: number) => {
  s.v += (stiffness * (goal - s.x) - damping * s.v) * dt
  s.x += s.v * dt
}

let raf = 0
let last = 0
const tick = (now: number) => {
  raf = requestAnimationFrame(tick)
  const frame = frameRef.value
  if (!frame) return
  const dt = Math.min(0.033, last ? (now - last) / 1000 : 1 / 60)
  last = now
  const t = now / 1000

  let goalX: number
  let goalY: number
  const idle = !pointer.seen || now - pointer.lastMove > 3500
  if (idle) {
    // Curious idle wander when the visitor isn't moving the cursor.
    goalX = Math.sin(t * 0.55) * 0.55 + Math.sin(t * 1.3) * 0.15
    goalY = Math.cos(t * 0.4) * 0.3
  } else {
    const rect = frame.getBoundingClientRect()
    const dx = pointer.x - (rect.left + rect.width / 2)
    const dy = pointer.y - (rect.top + rect.height / 2)
    const a = (ANGLE[shown.value.edge] * Math.PI) / 180
    const lx = dx * Math.cos(a) + dy * Math.sin(a)
    const ly = -dx * Math.sin(a) + dy * Math.cos(a)
    const len = Math.hypot(lx, ly) + 140
    goalX = lx / len
    goalY = ly / len
  }

  const hover = isHovering.value
  step(springs.lookX, goalX, 140, 18, dt)
  step(springs.lookY, goalY, 140, 18, dt)
  const tiltGoal = springs.lookX.x * 9 + (idle ? Math.sin(t * 0.35) * 6 : 0) + (hover ? -4 : 0)
  step(springs.tilt, tiltGoal, 90, 13, dt)
  // Ears: soft, under-damped springs that trail the head for natural follow-through.
  const perk = hover ? 16 + Math.sin(t * 14) * 3 : 0
  step(springs.earL, -20 - perk - springs.tilt.v * 0.9, 55, 5.5, dt)
  step(springs.earR, 20 + perk - springs.tilt.v * 0.9, 55, 5.5, dt)
  step(springs.lift, hover ? 1 : 0, 120, 14, dt)

  const style = frame.style
  style.setProperty('--look-x', springs.lookX.x.toFixed(4))
  style.setProperty('--look-y', springs.lookY.x.toFixed(4))
  style.setProperty('--tilt', springs.tilt.x.toFixed(3))
  style.setProperty('--ear-l', springs.earL.x.toFixed(3))
  style.setProperty('--ear-r', springs.earR.x.toFixed(3))
  style.setProperty('--lift', springs.lift.x.toFixed(4))
}

const onPointerMove = (event: PointerEvent) => {
  pointer.x = event.clientX
  pointer.y = event.clientY
  pointer.seen = true
  pointer.lastMove = performance.now()
}

// --- Blinking --------------------------------------------------------------
let blinkTimer: ReturnType<typeof setTimeout> | null = null
const blink = () => {
  const frame = frameRef.value
  if (frame) {
    frame.classList.add('is-blinking')
    setTimeout(() => frame.classList.remove('is-blinking'), 140)
    if (Math.random() < 0.25) {
      setTimeout(() => frame.classList.add('is-blinking'), 260)
      setTimeout(() => frame.classList.remove('is-blinking'), 400)
    }
  }
  blinkTimer = setTimeout(blink, 2200 + Math.random() * 3800)
}

// --- Scroll docking (IntersectionObserver instead of per-scroll layout reads)
let observer: IntersectionObserver | null = null
const onScroll = () => {
  if (isScrolledDown.value && scrolledOverride.value) scrolledOverride.value = null
}

watch(isScrolledDown, (down) => {
  if (down && !bubbleDismissed.value) dismissBubble()
})

let introTimer: ReturnType<typeof setTimeout> | null = null
const introduce = () => {
  introTimer = setTimeout(async () => {
    await relocate()
    if (!bubbleDismissed.value && !isScrolledDown.value) {
      introTimer = setTimeout(() => {
        if (!bubbleDismissed.value) showBubble.value = true
      }, 500)
    }
  }, 700)
}

onMounted(() => {
  requestAnimationFrame(() => {
    const hero = document.getElementById('hero')
    if (!hero) return
    observer = new IntersectionObserver(
      ([entry]) => {
        if (!entry) return
        isScrolledDown.value = !entry.isIntersecting && entry.boundingClientRect.top < 0
      },
      { rootMargin: '0px 0px -50% 0px' },
    )
    observer.observe(hero)
  })

  window.addEventListener('scroll', onScroll, { passive: true })
  if (!reduceMotion) {
    window.addEventListener('pointermove', onPointerMove, { passive: true })
    raf = requestAnimationFrame(tick)
    blinkTimer = setTimeout(blink, 1800)
  }

  if (!isAppLoading.value) introduce()
  else {
    const stop = watch(isAppLoading, (loading) => {
      if (!loading) {
        stop()
        introduce()
      }
    })
  }
})

onBeforeUnmount(() => {
  cancelAnimationFrame(raf)
  observer?.disconnect()
  window.removeEventListener('scroll', onScroll)
  window.removeEventListener('pointermove', onPointerMove)
  if (blinkTimer) clearTimeout(blinkTimer)
  if (introTimer) clearTimeout(introTimer)
})
</script>

<template>
  <div class="contents">
    <div class="dog-anchor" :style="anchorStyle">
      <div ref="frameRef" class="dog-frame" :class="{ 'is-happy': isHovering }" :style="frameStyle">
        <div class="dog-peek" :class="{ 'is-hidden': isHidden, 'is-docked': shown.docked }">
          <!-- Speech bubble -->
          <Transition name="dog-bubble">
            <div v-if="showBubble && !isHidden && shown.edge === 'bottom'" class="dog-bubble">
              <span>Click me!</span>
            </div>
          </Transition>

          <button
            type="button"
            class="dog-button"
            aria-label="Pet the dog"
            @click="handleClick"
            @pointerenter="onPointerEnter"
            @pointerleave="onPointerLeave"
          >
            <div class="dog-bob">
              <div ref="squashRef" class="dog-squash">
                <div class="dog-head">
                  <div class="dog-ear dog-ear--l"><div class="dog-ear-inner" /></div>
                  <div class="dog-ear dog-ear--r"><div class="dog-ear-inner" /></div>
                  <div class="dog-skull" />
                  <div class="dog-face">
                    <div class="dog-patch" />
                    <div class="dog-eye dog-eye--l"><div class="dog-eyeball" /></div>
                    <div class="dog-eye dog-eye--r"><div class="dog-eyeball" /></div>
                    <div class="dog-cheek dog-cheek--l" />
                    <div class="dog-cheek dog-cheek--r" />
                    <div class="dog-muzzle">
                      <div class="dog-tongue" />
                      <div class="dog-nose" />
                      <div class="dog-mouth"><span /><span /></div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </button>
        </div>
      </div>
    </div>

    <!-- Hearts burst (screen-space so they stay put while the dog relocates) -->
    <span
      v-for="heart in hearts"
      :key="heart.id"
      class="dog-heart"
      aria-hidden="true"
      :style="{
        left: `${heart.x}px`,
        top: `${heart.y}px`,
        '--dx': `${heart.dx}px`,
        '--dy': `${heart.dy}px`,
        animationDelay: `${heart.delay}ms`,
      }"
      >♥</span
    >
  </div>
</template>

<style scoped>
.dog-anchor {
  position: fixed;
  z-index: 50;
  width: 0;
  height: 0;
  --size: 7rem;
  --ease-out-back: cubic-bezier(0.34, 1.56, 0.64, 1);
  --ease-in-back: cubic-bezier(0.6, -0.28, 0.735, 0.045);
}
@media (min-width: 640px) {
  .dog-anchor {
    --size: 8rem;
  }
}

.dog-frame {
  --look-x: 0;
  --look-y: 0;
  --tilt: 0;
  --ear-l: -20;
  --ear-r: 20;
  --lift: 0;
  position: absolute;
  left: calc(var(--size) * -0.5);
  bottom: 0;
  width: var(--size);
  height: var(--size);
  transform-origin: 50% 100%;
  transform: rotate(var(--angle));
  pointer-events: none;
}

/* Peek / hide / dock */
.dog-peek {
  position: absolute;
  inset: 0;
  transform-origin: 50% 100%;
  transform: scale(1) translateY(30%);
  transition: transform 700ms var(--ease-out-back);
  will-change: transform;
}
.dog-peek.is-docked {
  transform: scale(0.55) translateY(30%);
}
.dog-peek.is-hidden {
  transform: scale(1) translateY(120%);
  transition: transform 380ms var(--ease-in-back);
}
.dog-peek.is-docked.is-hidden {
  transform: scale(0.55) translateY(120%);
}

.dog-button {
  position: absolute;
  inset: 0;
  padding: 0;
  border: 0;
  background: none;
  cursor: pointer;
  pointer-events: auto;
  border-radius: 46%;
  -webkit-tap-highlight-color: transparent;
}
.dog-button:focus-visible {
  outline: 2px solid var(--ring, #10b981);
  outline-offset: 6px;
}

.dog-bob {
  position: absolute;
  inset: 0;
  animation: dog-bob 3.4s ease-in-out infinite;
}
.is-docked .dog-bob {
  animation-duration: 4.6s;
}
.dog-squash {
  position: absolute;
  inset: 0;
  transform-origin: 50% 100%;
}

.dog-head {
  position: absolute;
  inset: 0;
  transform-origin: 50% 90%;
  transform: rotate(calc(var(--tilt) * 1deg));
  translate: 0 calc(var(--lift) * -9%);
}

/* Ears: hang from the top and swing on springs */
.dog-ear {
  position: absolute;
  top: 2%;
  width: 34%;
  height: 60%;
  border-radius: 48% 48% 55% 55% / 30% 30% 70% 70%;
  background: linear-gradient(170deg, #b45309 0%, #92400e 60%, #78350f 100%);
  box-shadow:
    inset 0 -8px 14px rgba(0, 0, 0, 0.22),
    0 6px 14px -6px rgba(69, 26, 3, 0.5);
  transform-origin: 50% 6%;
}
.dog-ear--l {
  left: -9%;
  transform: rotate(calc(var(--ear-l) * 1deg));
}
.dog-ear--r {
  right: -9%;
  transform: rotate(calc(var(--ear-r) * 1deg));
}
.dog-ear-inner {
  position: absolute;
  inset: 22% 24% 14%;
  border-radius: inherit;
  background: linear-gradient(180deg, rgba(251, 146, 60, 0) 0%, rgba(253, 164, 175, 0.45) 100%);
}

.dog-skull {
  position: absolute;
  inset: 0;
  border-radius: 47% 47% 43% 43% / 52% 52% 46% 46%;
  background:
    radial-gradient(120% 90% at 32% 22%, rgba(255, 255, 255, 0.45) 0%, transparent 38%),
    radial-gradient(130% 120% at 50% 30%, #fcd34d 0%, #f59e0b 52%, #d97706 100%);
  box-shadow:
    inset -8px -12px 22px rgba(146, 64, 14, 0.38),
    inset 6px 8px 16px rgba(255, 255, 255, 0.28),
    0 22px 34px -14px rgba(120, 53, 15, 0.55),
    0 4px 10px -4px rgba(0, 0, 0, 0.25);
  animation: dog-breathe 3.2s ease-in-out infinite;
}

.dog-face {
  position: absolute;
  inset: 0;
  transform: translate(calc(var(--look-x) * 7%), calc(var(--look-y) * 5%));
}

.dog-patch {
  position: absolute;
  top: 22%;
  left: 54%;
  width: 26%;
  height: 26%;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(180, 83, 9, 0.45) 0%, rgba(180, 83, 9, 0) 70%);
}

.dog-eye {
  position: absolute;
  top: 35%;
  width: 13%;
  height: 16%;
  transform: translate(calc(var(--look-x) * 22%), calc(var(--look-y) * 16%));
}
.dog-eye--l {
  left: 27%;
}
.dog-eye--r {
  right: 27%;
}
.dog-eyeball {
  position: absolute;
  inset: 0;
  border-radius: 50%;
  background: radial-gradient(circle at 50% 60%, #292524 0%, #0c0a09 75%);
  box-shadow: 0 1px 0 rgba(255, 255, 255, 0.25);
  transform-origin: 50% 55%;
  transition: transform 90ms ease-out;
}
.dog-eyeball::before,
.dog-eyeball::after {
  content: '';
  position: absolute;
  border-radius: 50%;
  background: #fff;
}
.dog-eyeball::before {
  top: 16%;
  left: 20%;
  width: 38%;
  height: 32%;
}
.dog-eyeball::after {
  bottom: 22%;
  right: 22%;
  width: 16%;
  height: 14%;
  opacity: 0.7;
}
.is-happy .dog-eyeball {
  transform: scaleY(0.55) translateY(10%);
}
.is-blinking .dog-eyeball {
  transform: scaleY(0.08);
}

.dog-cheek {
  position: absolute;
  top: 53%;
  width: 17%;
  height: 9%;
  border-radius: 50%;
  background: radial-gradient(closest-side, rgba(244, 63, 94, 0.55), rgba(244, 63, 94, 0));
  opacity: 0.75;
  transition: opacity 300ms ease;
}
.dog-cheek--l {
  left: 13%;
}
.dog-cheek--r {
  right: 13%;
}
.is-happy .dog-cheek {
  opacity: 1;
}

.dog-muzzle {
  position: absolute;
  top: 49%;
  left: 50%;
  width: 46%;
  height: 32%;
  transform: translateX(-50%);
  border-radius: 50% 50% 46% 46% / 55% 55% 45% 45%;
  background: radial-gradient(110% 100% at 50% 25%, #fffbeb 0%, #fef3c7 55%, #fde2b3 100%);
  box-shadow:
    inset 0 -4px 8px rgba(180, 83, 9, 0.18),
    0 3px 6px -2px rgba(120, 53, 15, 0.3);
}
.dog-nose {
  position: absolute;
  top: 9%;
  left: 50%;
  width: 36%;
  height: 28%;
  transform: translateX(-50%);
  border-radius: 50% 50% 46% 46% / 62% 62% 38% 38%;
  background: radial-gradient(circle at 38% 30%, #78716c 0%, #1c1917 55%);
}
.dog-nose::after {
  content: '';
  position: absolute;
  top: 18%;
  left: 24%;
  width: 30%;
  height: 22%;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.55);
}
.dog-mouth {
  position: absolute;
  top: 36%;
  left: 50%;
  display: flex;
  width: 46%;
  height: 26%;
  transform: translateX(-50%);
}
.dog-mouth span {
  flex: 1;
  border-bottom: 2px solid #44403c;
  border-radius: 0 0 50% 50%;
}
.dog-mouth span:first-child {
  border-right: 2px solid #44403c;
  border-bottom-right-radius: 60%;
}
.dog-mouth span:last-child {
  border-left: 2px solid #44403c;
  border-bottom-left-radius: 60%;
}
.dog-tongue {
  position: absolute;
  top: 56%;
  left: 50%;
  width: 26%;
  height: 52%;
  margin-left: -13%;
  border-radius: 20% 20% 50% 50% / 15% 15% 60% 60%;
  background: linear-gradient(180deg, #fb7185 0%, #e11d48 100%);
  box-shadow: inset 0 -3px 4px rgba(136, 19, 55, 0.3);
  transform-origin: 50% 0;
  animation: dog-pant 0.9s ease-in-out infinite;
}
.dog-tongue::after {
  content: '';
  position: absolute;
  top: 20%;
  bottom: 30%;
  left: 50%;
  width: 1.5px;
  margin-left: -0.75px;
  border-radius: 1px;
  background: rgba(136, 19, 55, 0.35);
}
.is-happy .dog-tongue {
  animation: dog-wag 0.32s ease-in-out infinite;
}

/* Speech bubble */
.dog-bubble {
  position: absolute;
  bottom: calc(100% + 0.75rem);
  left: 50%;
  translate: -50% 0;
  pointer-events: none;
}
.dog-bubble span {
  position: relative;
  display: block;
  padding: 0.375rem 0.75rem;
  border-radius: 9999px;
  background: var(--foreground, #111);
  color: var(--background, #fff);
  font-size: 0.75rem;
  font-weight: 700;
  white-space: nowrap;
  box-shadow: 0 10px 24px -10px rgba(0, 0, 0, 0.5);
  animation: dog-bubble-float 2.2s ease-in-out infinite;
}
.dog-bubble span::after {
  content: '';
  position: absolute;
  bottom: -5px;
  left: 50%;
  width: 10px;
  height: 10px;
  margin-left: -5px;
  border-radius: 2px;
  background: inherit;
  transform: rotate(45deg);
}
.dog-bubble-enter-active {
  transition:
    opacity 400ms ease,
    transform 500ms var(--ease-out-back);
}
.dog-bubble-leave-active {
  transition:
    opacity 200ms ease,
    transform 200ms ease-in;
}
.dog-bubble-enter-from,
.dog-bubble-leave-to {
  opacity: 0;
  transform: translateY(6px) scale(0.8);
}

/* Hearts */
.dog-heart {
  position: fixed;
  z-index: 51;
  margin: -0.6rem 0 0 -0.4rem;
  color: #f43f5e;
  font-size: 1.1rem;
  line-height: 1;
  text-shadow: 0 2px 8px rgba(244, 63, 94, 0.45);
  pointer-events: none;
  opacity: 0;
  animation: dog-heart 1s cubic-bezier(0.22, 1, 0.36, 1) forwards;
}

@keyframes dog-bob {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-5%);
  }
}
@keyframes dog-breathe {
  0%,
  100% {
    transform: scale(1, 1);
  }
  50% {
    transform: scale(1.015, 0.99);
  }
}
@keyframes dog-pant {
  0%,
  100% {
    transform: scaleY(1);
  }
  50% {
    transform: scaleY(1.12);
  }
}
@keyframes dog-wag {
  0%,
  100% {
    transform: rotate(-7deg) scaleY(1.1);
  }
  50% {
    transform: rotate(7deg) scaleY(1.18);
  }
}
@keyframes dog-bubble-float {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-4px);
  }
}
@keyframes dog-heart {
  0% {
    opacity: 0;
    transform: translate(0, 0) scale(0.4);
  }
  20% {
    opacity: 1;
    transform: translate(calc(var(--dx) * 0.25), calc(var(--dy) * 0.25)) scale(1.15);
  }
  100% {
    opacity: 0;
    transform: translate(var(--dx), var(--dy)) scale(0.8);
  }
}

@media (prefers-reduced-motion: reduce) {
  .dog-bob,
  .dog-skull,
  .dog-tongue,
  .is-happy .dog-tongue,
  .dog-bubble span {
    animation: none;
  }
  .dog-peek,
  .dog-peek.is-hidden {
    transition-duration: 1ms;
  }
}
</style>
