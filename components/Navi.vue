<template>
  <div class="navi">
    <swiper-container
      ref="containerRef"
      @pointerdown="onPointerDown"
      @pointermove="onPointerMove"
      @pointerup="onPointerUp"
      @pointercancel="onPointerUp"
      @click.capture="onClickCapture"
      @dragstart.prevent
    >
      <swiper-wrapper
        :style="trackStyle"
        @transitionend.self="onTransitionEnd"
      >
        <swiper-slide
          v-for="(slide, i) in renderedSlides"
          :key="i"
          :aria-hidden="i === 0 || i === renderedSlides.length - 1"
        >
          <NaviImage :href="slide.href" :src="slide.src" />
        </swiper-slide>
      </swiper-wrapper>
    </swiper-container>
  </div>
</template>

<script setup>
import NaviImage from "./NaviImage.vue"
import "../assets/sass/hooper.scss"

const slides = [
  { src: "arkw_lab.webp" },
  {
    href: "https://arkw.net/products/pc_game/more_subway_nagoya/",
    src: "more_subway_nagoya.webp",
  },
  { href: "https://arkw.work/doujin/", src: "doujin.webp" },
  {
    href: "https://arkw.net/products/pc_game/hakotan/",
    src: "hakotan.webp",
  },
  {
    href: "https://arkw.net/products/pc_game/hiragana_erase/",
    src: "hiragana_erase.webp",
  },
  {
    href: "https://play.google.com/store/apps/details?id=jp.arkw.swarmskytox",
    src: "swarmskytox.webp",
  },
  {
    href: "https://arkw.net/products/web/prohaya/",
    src: "prohaya.webp",
  },
]

const AUTOPLAY_DELAY = 4000
const SPEED = 300
const LONG_SWIPE_RATIO = 0.5
const SHORT_SWIPE_TIME = 300
const DRAG_THRESHOLD = 5

const renderedSlides = [slides[slides.length - 1], ...slides, slides[0]]

const containerRef = ref(null)
const index = ref(1)
const animate = ref(false)
const dragOffset = ref(0)
const dragging = ref(false)

const trackStyle = computed(() => ({
  transform: `translate3d(calc(${-index.value * 100}% + ${dragOffset.value}px), 0, 0)`,
  transition:
    animate.value && !dragging.value ? `transform ${SPEED}ms ease` : "none",
}))

let timer = null
let transitioning = false

const goTo = (next) => {
  animate.value = true
  transitioning = true
  index.value = next
}

const onTransitionEnd = () => {
  transitioning = false
  animate.value = false
  if (index.value === 0) index.value = slides.length
  else if (index.value === slides.length + 1) index.value = 1
  startAutoplay()
}

const stopAutoplay = () => {
  if (timer) clearTimeout(timer)
  timer = null
}

const startAutoplay = () => {
  stopAutoplay()
  if (typeof document !== "undefined" && document.hidden) return
  timer = setTimeout(() => goTo(index.value + 1), AUTOPLAY_DELAY)
}

let pointerId = null
let startX = 0
let startY = 0
let startTime = 0
let moved = false
let suppressClick = false

const onPointerDown = (e) => {
  if (transitioning || (e.pointerType === "mouse" && e.button !== 0)) return
  pointerId = e.pointerId
  startX = e.clientX
  startY = e.clientY
  startTime = Date.now()
  moved = false
  suppressClick = false
  stopAutoplay()
}

const onPointerMove = (e) => {
  if (e.pointerId !== pointerId) return
  const dx = e.clientX - startX
  const dy = e.clientY - startY
  if (!moved) {
    if (Math.abs(dx) < DRAG_THRESHOLD && Math.abs(dy) < DRAG_THRESHOLD) return
    if (Math.abs(dy) > Math.abs(dx)) {
      pointerId = null
      startAutoplay()
      return
    }
    moved = true
    dragging.value = true
    containerRef.value?.setPointerCapture(e.pointerId)
  }
  dragOffset.value = dx
}

const onPointerUp = (e) => {
  if (e.pointerId !== pointerId) return
  pointerId = null
  if (!moved) {
    startAutoplay()
    return
  }
  suppressClick = true
  const dx = dragOffset.value
  const width = containerRef.value?.clientWidth || 1
  const elapsed = Date.now() - startTime
  const shouldMove =
    Math.abs(dx) > width * LONG_SWIPE_RATIO ||
    (elapsed < SHORT_SWIPE_TIME && Math.abs(dx) > DRAG_THRESHOLD * 2)

  dragging.value = false
  dragOffset.value = 0
  if (shouldMove) {
    goTo(index.value + (dx < 0 ? 1 : -1))
  } else if (dx !== 0) {
    animate.value = true
    transitioning = true
  } else {
    startAutoplay()
  }
}

const onClickCapture = (e) => {
  if (suppressClick) {
    e.preventDefault()
    e.stopPropagation()
    suppressClick = false
  }
}

const onVisibilityChange = () => {
  if (document.hidden) stopAutoplay()
  else if (!transitioning && pointerId === null) startAutoplay()
}

onMounted(() => {
  startAutoplay()
  document.addEventListener("visibilitychange", onVisibilityChange)
})

onBeforeUnmount(() => {
  stopAutoplay()
  document.removeEventListener("visibilitychange", onVisibilityChange)
})
</script>
