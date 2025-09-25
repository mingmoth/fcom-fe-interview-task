<template>
  <div>
    <h1 class="text-2xl font-bold">Q4</h1>
    <code-section code="Each time getData function is executed, it will return a random number. Please design a cache function, which can cache the result of the function in 5 seconds" />
    <VideoCard :source="vQ4" />
    
    <Separator />
    
    <h2 class="text-lg">Show Data here: {{ data }}</h2>

    <div class="flex gap-2 my-2">
      <button @click="run" :disabled="isRunning || isPaused">Run</button>
      <button @click="pause" :disabled="!isRunning || isPaused">Pause</button>
      <button @click="resume" :disabled="!isPaused">Continue</button>
      <button @click="restart">Restart</button>
    </div>

    <div class="text-sm text-gray-500">
      Remaining: {{ Math.ceil(remainingMs / 1000) }}s
      <span v-if="isPaused">(paused)</span>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref, computed } from 'vue'
import vQ4 from '@/assets/q4.mov'

defineOptions({
  name: 'Q4',
})

/**
 * 單純回傳一個隨機數
 * Simply return a random number
 */
function getData() {
  const randomNumber = Math.random();
  return randomNumber;
}

/**
 * 請設計一個 cache 函數，在 5 秒內重複觸發 getData 函數時，只會回傳上一次的結果
 * Please design a cache function, which can cache the result of the function in 5 seconds
 */
function cache(fn: () => number, time = 5000) {
  let lastValue: number = fn()
  let lastTime = Date.now()              // 上次產生數字的「起算時間」
  let paused = false
  let pauseStart = 0

  const getter = () => {
    const now = Date.now()
    if (!paused && (now - lastTime) >= time) {
      lastValue = fn()
      lastTime = now
    }
    return lastValue
  }

  getter.pause = () => {
    if (paused) return
    paused = true
    pauseStart = Date.now()
  }

  getter.resume = () => {
    if (!paused) return
    const pausedDuration = Date.now() - pauseStart
    // 將 lastTime 往後平移，使暫停這段時間不計入 TTL
    lastTime += pausedDuration
    paused = false
    pauseStart = 0
  }

  getter.isPaused = () => paused

  // 計算剩餘 TTL（毫秒）；暫停中以 pauseStart 固定點來算經過時間
  getter.remainingMs = () => {
    const now = Date.now()
    const elapsed = paused ? (pauseStart - lastTime) : (now - lastTime)
    return Math.max(0, time - elapsed)
  }

  return getter as typeof fn & {
    pause: () => void
    resume: () => void
    isPaused: () => boolean
    remainingMs: () => number
  }
}

/**
 * number: 隨機數 Random number
 * count: 執行次數 Execution count
 */
const data = ref<{ number: number; count: number }>({ number: 0, count: 0 })
let count = 0

const cachedGetData = cache(getData, 5000)

let timer: number | null = null

const isRunning = ref(false)
const isPaused = ref(false)

// 剩餘秒數
const remainingMs = computed(() => cachedGetData.remainingMs())

/**
 * 設計一個 run 函數, 每秒執行一次 cache 函數, 並且將結果寫入 data
 * Please design a run function, which can execute the cache function once per second, and write the result to data
 */
function run() {
  if (isRunning.value || isPaused.value) return
  isRunning.value = true
  timer = window.setInterval(() => {
    count++
    data.value = {
      number: cachedGetData(),
      count
    }
  }, 1000)
}

function pause() {
  if (!isRunning.value || isPaused.value) return
  if (timer) {
    clearInterval(timer)
    timer = null
  }
  cachedGetData.pause()
  isRunning.value = false
  isPaused.value = true
}

function resume() {
  if (!isPaused.value) return
  cachedGetData.resume()
  isPaused.value = false
  run() // 恢復每秒執行（Run/Continue 按鈕在執行中會禁用）
}

/**
 * Restart：停止→重設 count 和 data；不自動啟動
 * 也暫停 cache 的 TTL（對齊「停止」語意）
 */
function restart() {
  // 停止 interval
  if (timer) {
    clearInterval(timer)
    timer = null
  }

  // 重設畫面資料
  count = 0
  data.value = { number: 0, count: 0 }

  isRunning.value = false
  isPaused.value = false
}
</script>

<style>

</style>