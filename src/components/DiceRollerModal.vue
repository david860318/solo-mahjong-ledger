<script setup lang="ts">
import { ref, computed } from 'vue';
import { X, Dices, RotateCcw, Crown } from 'lucide-vue-next';
import { useLiveGameStore } from '../stores/useLiveGameStore';

const emit = defineEmits(['close']);
const liveStore = useLiveGameStore();

const dice = ref<[number, number, number]>([1, 4, 6]);
const isRolling = ref(false);
const hasRolled = ref(false);

// 台灣麻將傳統：1點與4點為紅色
const isRedPip = (val: number) => val === 1 || val === 4;

// 每顆骰子 3x3 網格的點數位置 (1~9)
const pipPositions: Record<number, number[]> = {
  1: [5],
  2: [3, 7],
  3: [3, 5, 7],
  4: [1, 3, 7, 9],
  5: [1, 3, 5, 7, 9],
  6: [1, 3, 4, 6, 7, 9]
};

const totalPoints = computed(() => dice.value[0] + dice.value[1] + dice.value[2]);

// 台灣麻將規則：從莊家（1點）開始逆時針數（1:莊家, 2:下家, 3:對家, 4:上家）
const targetOffset = computed(() => (totalPoints.value - 1) % 4);

const targetSeatIndex = computed(() => {
  return (liveStore.currentDealerIndex + targetOffset.value) % 4;
});

const relativePositionName = computed(() => {
  const names = ['莊家 (自家門前)', '莊家下家 (右手邊)', '莊家對家 (對面)', '莊家上家 (左手邊)'];
  return names[targetOffset.value];
});

const windLabel = computed(() => ['東', '南', '西', '北'][targetSeatIndex.value]);

function rollDice() {
  if (isRolling.value) return;
  isRolling.value = true;
  hasRolled.value = true;

  if ('vibrate' in navigator) {
    navigator.vibrate([30, 40, 30, 40, 50]);
  }

  let ticks = 0;
  const maxTicks = 12;
  const interval = setInterval(() => {
    dice.value = [
      Math.floor(Math.random() * 6) + 1,
      Math.floor(Math.random() * 6) + 1,
      Math.floor(Math.random() * 6) + 1
    ];
    ticks++;
    if (ticks >= maxTicks) {
      clearInterval(interval);
      isRolling.value = false;
    }
  }, 55);
}

// 抓位用：直接將擲出來的方位設為當前莊家
function applyAsDealer() {
  liveStore.currentDealerIndex = targetSeatIndex.value;
  liveStore.dealerStreak = 0;
  liveStore.syncSessionToCloud();
  emit('close');
}
</script>

<template>
  <div class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-table-800 border border-table-border w-full max-w-md rounded-3xl p-6 shadow-2xl space-y-5 relative">
      <!-- 標題列 -->
      <div class="flex items-center justify-between pb-3 border-b border-table-border">
        <div class="flex items-center gap-2">
          <Dices class="w-5 h-5 text-gold-400" />
          <h3 class="text-base font-black text-gold-400">台灣麻將三顆骰子</h3>
        </div>
        <button @click="$emit('close')" class="p-1 text-gray-400 hover:text-white rounded-lg bg-table-900/50">
          <X class="w-5 h-5" />
        </button>
      </div>

      <!-- 骰子展示區 (綠色絨布盤) -->
      <div class="bg-gradient-to-b from-[#133e2e] to-[#0a241a] border-2 border-table-border rounded-2xl p-6 flex flex-col items-center justify-center shadow-inner">
        <div class="flex items-center justify-center gap-4 sm:gap-6 my-2">
          <div
            v-for="(val, idx) in dice"
            :key="idx"
            class="w-16 h-16 sm:w-20 sm:h-20 bg-gradient-to-br from-white to-gray-200 rounded-2xl shadow-[0_6px_0_#9ca3af,0_10px_15px_rgba(0,0,0,0.5)] border border-gray-300 p-2.5 grid grid-cols-3 grid-rows-3 place-items-center transition-transform duration-100"
            :class="{ 'animate-bounce scale-105': isRolling }"
          >
            <div
              v-for="cell in 9"
              :key="cell"
              class="w-full h-full flex items-center justify-center"
            >
              <span
                v-if="pipPositions[val].includes(cell)"
                class="rounded-full shadow-inner transition-all"
                :class="[
                  isRedPip(val) ? 'bg-rose-600' : 'bg-slate-900',
                  val === 1 ? 'w-5 h-5 sm:w-6 sm:h-6' : 'w-3 h-3 sm:w-3.5 sm:h-3.5'
                ]"
              ></span>
            </div>
          </div>
        </div>

        <!-- 總點數徽章 -->
        <div class="mt-4 text-center">
          <span class="text-xs text-gray-400">總計點數</span>
          <div class="text-3xl font-black font-mono text-gold-400 tracking-wider">
            {{ isRolling ? '...' : `${totalPoints} 點` }}
          </div>
        </div>
      </div>

      <!-- 開門 / 抓牌位置智能提示 -->
      <div class="bg-table-900/90 border border-table-border rounded-2xl p-4 space-y-2.5">
        <div class="flex items-center justify-between text-xs">
          <span class="text-gray-400">從當前莊家 ({{ liveStore.players[liveStore.currentDealerIndex].name }}) 算起：</span>
          <span class="font-bold text-emerald-400 bg-emerald-500/10 px-2 py-0.5 rounded border border-emerald-500/30">
            {{ relativePositionName }}
          </span>
        </div>

        <div class="pt-2 border-t border-table-border/60 flex items-center justify-between">
          <div>
            <div class="text-xs text-gray-400">開門抓牌位置</div>
            <div class="text-sm font-black text-gray-100 mt-0.5">
              <span class="text-gold-400">{{ windLabel }}家 ({{ liveStore.players[targetSeatIndex].name }})</span> 門前
            </div>
          </div>
          <div class="text-right">
            <div class="text-xs text-gray-400">右側保留墩數</div>
            <div class="text-base font-black text-amber-400 font-mono">
              留 {{ totalPoints }} 墩抓牌
            </div>
          </div>
        </div>

        <!-- 若尚未開打 (0把)，提供抓位定莊快捷鍵 -->
        <div v-if="liveStore.logs.length === 0 && hasRolled && !isRolling" class="pt-2">
          <button
            type="button"
            @click="applyAsDealer"
            class="w-full py-2 bg-table-800 hover:bg-table-700 border border-gold-500/40 text-gold-400 text-xs font-bold rounded-xl flex items-center justify-center gap-1.5 transition-all"
          >
            <Crown class="w-3.5 h-3.5" /> 抓位用：設「{{ liveStore.players[targetSeatIndex].name }}」為開局莊家
          </button>
        </div>
      </div>

      <!-- 擲骰按鈕 -->
      <button
        type="button"
        @click="rollDice"
        :disabled="isRolling"
        class="w-full py-3.5 bg-gradient-to-r from-gold-500 to-amber-500 hover:from-gold-400 text-table-900 font-black rounded-xl text-base shadow-lg shadow-gold-500/20 active:scale-[0.98] transition-all flex items-center justify-center gap-2 disabled:opacity-60"
      >
        <RotateCcw class="w-5 h-5" :class="{ 'animate-spin': isRolling }" />
        {{ isRolling ? '擲骰中...' : '擲出三顆骰子' }}
      </button>
    </div>
  </div>
</template>