<template>
  <section>
    <ClientOnly>
      <VideoCard :source="vQ6" />
    </ClientOnly>

    <section>
      <div v-if="loading" class="text-slate-300">Loading matches…</div>
      <div v-else-if="errorMsg" class="text-red-300">{{ errorMsg }}</div>

      <div
        v-else
        v-for="m in matches"
        :key="m.id"
        class="space-y-4"
      >
        <h3 class="text-center text-xl font-semibold tracking-wide text-slate-100">
          {{ m.title }}
        </h3>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
          <button
            v-for="o in m.outcomes"
            :key="o.key"
            type="button"
            class="w-full rounded-xl border px-4 py-4 text-lg font-semibold transition cursor-pointer"
            :class="buttonClass(m.id, o.key)"
            @click="toggle(m.id, o.key)"
            @keyup.enter.space.prevent="toggle(m.id, o.key)"
          >
            {{ o.label }}: {{ formatOdds(o.odd) }}
          </button>
        </div>
      </div>
    </section>

    <!-- 總 Odds -->
    <section class="mt-6">
      <p class="text-slate-200 text-lg">
        Selected Odds：
        <span v-if="hasAnyConflict" class="font-bold">
          {{ formatOdds(totalMin) }} ~ {{ formatOdds(totalMax) }}
        </span>
        <span v-else class="font-bold">
          {{ formatOdds(totalSingle) }}
        </span>
      </p>
      <!-- <p v-if="hasAnyConflict" class="text-red-300 text-sm mt-1">
        （出現互斥：同一場同時選擇多個結果，顯示可落在的賠率範圍）
      </p> -->
    </section>
  </section>
</template>

<script lang="ts" setup>
import { computed, reactive, ref, onMounted } from 'vue'
import vQ6 from '@/assets/q6.mov'
import res from '@/public/matches.json'

defineOptions({
  name: 'Q6',
})

/** ----- 型別 ----- */
type OutcomeKey = 'home' | 'draw' | 'away'
interface Outcome {
  key: OutcomeKey
  label: string
  odd: number
}
interface Match {
  id: string | number
  title: string
  outcomes: Outcome[]
}

/** ----- 狀態 ----- */
const matches = ref<Match[]>([])
const loading = ref(true)
const errorMsg = ref('')

/** selected[matchId] = Set<OutcomeKey> */
const selected = reactive<Record<string | number, Set<OutcomeKey>>>({})

/** 從 public/matches.json 讀取並轉換為內部結構 */
onMounted(async () => {
  try {
    // const res = await fetch('/matches.json', { cache: 'no-store' })
    // if (!res.ok) throw new Error(`HTTP ${res.status}`)
    const raw = await res as Array<{
      id: number
      homeTeam: string
      awayTeam: string
      homeTeamOdds: number
      drawOdds: number
      awayTeamOdds: number
    }>

    matches.value = raw.map((r) => ({
      id: r.id,
      title: `${r.homeTeam}  vs  ${r.awayTeam}`,
      outcomes: [
        { key: 'home', label: 'Home', odd: r.homeTeamOdds },
        { key: 'draw', label: 'Draw', odd: r.drawOdds },
        { key: 'away', label: 'Away', odd: r.awayTeamOdds },
      ],
    }))

    // 初始化 selected
    for (const m of matches.value) {
      if (!selected[m.id]) selected[m.id] = new Set<OutcomeKey>()
    }
  } catch (e: any) {
    errorMsg.value = `載入比賽資料失敗：${e?.message ?? e}`
  } finally {
    loading.value = false
  }
})

/** 互動邏輯 */
function toggle(matchId: string | number, key: OutcomeKey) {
  const set = selected[matchId]
  if (!set) return
  set.has(key) ? set.delete(key) : set.add(key)
}

function isConflict(matchId: string | number) {
  const set = selected[matchId]
  return !!set && set.size >= 2
}

const hasAnyConflict = computed(() =>
  matches.value.some(m => isConflict(m.id))
)

function pickedOddsOf(match: Match) {
  const set = selected[match.id]
  if (!set || set.size === 0) return []
  return match.outcomes.filter(o => set.has(o.key)).map(o => o.odd)
}

/** 總賠率（無互斥時） */
const totalSingle = computed(() =>
  matches.value.reduce((acc, m) => {
    const arr = pickedOddsOf(m)
    return acc * (arr.length > 0 ? arr[0]! : 1)
  }, 1)
)

/** 存在互斥：以每場被選中的 min/max 相乘形成區間 */
const totalMin = computed(() =>
  matches.value.reduce((acc, m) => {
    const arr = pickedOddsOf(m)
    if (!arr.length) return acc * 1
    return acc * Math.min(...arr)
  }, 1)
)

const totalMax = computed(() =>
  matches.value.reduce((acc, m) => {
    const arr = pickedOddsOf(m)
    if (!arr.length) return acc * 1
    return acc * Math.max(...arr)
  }, 1)
)

/** 顯示用格式化 */
function formatOdds(n: number) {
  return n.toFixed(5).replace(/\.?0+$/, '')
}

/** 按鈕樣式（維持你現在的行為：被選中時白字；互斥紅底、非互斥綠底） */
function buttonClass(matchId: string | number, key: OutcomeKey) {
  const set = selected[matchId]
  const picked = !!set && set.has(key)
  const conflict = isConflict(matchId)

  if (picked && conflict) {
    return 'bg-red-500 border-red-500 text-white'
  }
  if (picked && !conflict) {
    return 'bg-green-500 border-green-500 text-white'
  }
  return 'bg-slate-100 border-slate-300 text-slate-800'
}
</script>

<style>

</style>