<template>
  <!-- 使用動態 Class 處理深色模式與注音字體調整 -->
  <div :class="['app-wrapper', { 'dark-mode': isDarkMode, 'phonetic-active': isPhonetic }]">
    <div class="stars"></div>

    <!-- 頂部標題列 -->
    <header class="navbar">
      <div class="nav-left">
        <a href="https://www.et.tku.edu.tw/" target="_blank" class="tk-link">
          <ruby v-if="isPhonetic">🚀 淡江教科系<rt>ㄉㄢˋㄐㄧㄤㄐㄧㄠㄎㄜㄒㄧˋ</rt></ruby>
          <span v-else>🚀 淡江教科系</span>
        </a>
      </div>
      <h1 class="main-title">
        <ruby v-if="isPhonetic">互動程式設計_12345<rt>ㄏㄨˋㄉㄨㄥˋㄔㄥˊㄕˋㄕㄜˋㄐㄧˋ_12345</rt></ruby>
        <span v-else>互動程式設計_12345</span>
      </h1>
      <div class="nav-right"></div> <!-- 保持標題置中用的空區塊 -->
    </header>

    <!-- 功能控制區 -->
    <section class="controls">
      <button @click="toggleMode" class="ctrl-btn">
        {{ isCountdown ? '切換現在時間' : '切換倒數計時' }}
      </button>
      <button @click="isPhonetic = !isPhonetic" class="ctrl-btn">
        {{ isPhonetic ? '隱藏注音' : '加上注音' }}
      </button>
      <button @click="isDarkMode = !isDarkMode" class="ctrl-btn">
        {{ isDarkMode ? '白底黑字' : '黑底白字' }}
      </button>
    </section>

    <!-- 時間顯示區 -->
    <section class="display-panel">
      <div class="time-container">
        <h2 class="mode-label">
          <ruby v-if="isPhonetic" class="floating">
            {{ isCountdown ? '倒數計時' : '現在時間' }}
            <rt>{{ isCountdown ? 'ㄉㄠˇㄕㄨˋㄐㄧˋㄕˊ' : 'ㄒㄧㄢˋㄗㄞˋㄕˊㄐㄧㄢ' }} 🪐</rt>
          </ruby>
          <span v-else class="floating">{{ isCountdown ? '倒數計時' : '現在時間' }} 🪐</span>
        </h2>
        <div class="time-value">{{ formattedTime }}</div>
      </div>
    </section>

    <!-- 資料輸入與顯示區 -->
    <section class="data-section">
      <div class="input-card">
        <div class="field">
          <label>監考時間：</label>
          <input v-model="formData.examTime" placeholder="例如：08:10 - 10:00" />
        </div>
        <div class="field">
          <label>考試科目：</label>
          <input v-model="formData.subject" placeholder="請輸入科目名稱" />
        </div>
        <div class="field">
          <label>監考老師：</label>
          <input v-model="formData.teacher" placeholder="請輸入老師姓名" />
        </div>
      </div>

      <div class="view-card">
        <h3>⭐ 監考資訊確認</h3>
        <p><strong>時間：</strong>{{ formData.examTime || '未輸入' }}</p>
        <p><strong>科目：</strong>{{ formData.subject || '未輸入' }}</p>
        <p><strong>老師：</strong>{{ formData.teacher || '未輸入' }}</p>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';

// 1. 狀態變數
const isDarkMode = ref(false);
const isPhonetic = ref(false);
const isCountdown = ref(false);
const now = ref(new Date());
const countdownSeconds = ref(3600); // 預設倒數 60 分鐘

const formData = ref({
  examTime: '',
  subject: '',
  teacher: ''
});

// 2. 計時邏輯
let timer = null;
const updateTime = () => {
  now.value = new Date();
  if (isCountdown.value && countdownSeconds.value > 0) {
    countdownSeconds.value--;
  }
};

onMounted(() => {
  timer = setInterval(updateTime, 1000);
});

onUnmounted(() => {
  clearInterval(timer);
});

// 3. 切換模式
const toggleMode = () => {
  isCountdown.value = !isCountdown.value;
  if (isCountdown.value) countdownSeconds.value = 3600; // 重置倒數
};

// 4. 格式化顯示
const formattedTime = computed(() => {
  if (isCountdown.value) {
    const m = Math.floor(countdownSeconds.value / 60);
    const s = countdownSeconds.value % 60;
    return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`;
  } else {
    return now.value.toLocaleTimeString('zh-TW', { hour12: false });
  }
});
</script>

<style scoped>
/* 基礎樣式 */
.app-wrapper {
  position: relative;
  min-height: 100vh;
  transition: background-color 0.3s, color 0.3s;
  font-family: 'PingFang TC', 'Microsoft JhengHei', sans-serif;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px;
  /* 淺色星雲主題 */
  background: radial-gradient(circle at center, #fff5f8 0%, #e0e7ff 100%);
  color: #5d5dff;
  overflow-x: hidden;
}

/* 深色太空模式 */
.dark-mode {
  background: radial-gradient(circle at center, #1b2735 0%, #090a0f 100%);
  color: #a5f3fc;
}

/* 星星背景效果 */
.stars {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  background-image: 
    radial-gradient(2px 2px at 20px 30px, #eee, rgba(0,0,0,0)),
    radial-gradient(2px 2px at 40px 70px, #fff, rgba(0,0,0,0)),
    radial-gradient(2px 2px at 50px 160px, #ddd, rgba(0,0,0,0));
  background-repeat: repeat;
  background-size: 200px 200px;
  opacity: 0.3;
}

.dark-mode .stars {
  opacity: 0.8;
}

/* 導航列 */
.navbar {
  width: 100%;
  max-width: 800px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 0;
  border-bottom: 2px dashed rgba(93, 93, 255, 0.3);
  margin-bottom: 20px;
}

.main-title {
  font-size: 2rem;
  text-align: center;
  flex: 1.5;
  color: #4b0082;
}

.tk-link {
  color: #007bff;
  text-decoration: none;
  font-weight: bold;
  padding: 8px 12px;
  border: 1px solid #007bff;
  border-radius: 4px;
}

/* 控制按鈕 */
.controls {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
  width: 100%;
  max-width: 800px;
  margin: 0 auto 30px;
}

.ctrl-btn {
  min-width: 160px;
  padding: 10px 20px;
  cursor: pointer;
  border-radius: 20px;
  border: 1px solid #555;
  background: #965cc6;
  transition: 0.2s;
}

.dark-mode .ctrl-btn {
  background: #333;
  color: white;
  border-color: #555;
}

/* 時間顯示 */
.display-panel {
  text-align: center;
  margin-bottom: 40px;
}

.time-value {
  font-size: 5rem;
  font-weight: bold;
  font-family: monospace;
}

/* 輸入與呈現區 */
.data-section {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  width: 100%;
  max-width: 800px;
}

.input-card, .view-card {
  padding: 20px;
  border-radius: 24px;
  background: rgba(255, 255, 255, 0.4);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.3);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.05);
}

.dark-mode .input-card, .dark-mode .view-card {
  background: rgba(255, 255, 255, 0.05);
  border-color: rgba(255, 255, 255, 0.1);
}

.field {
  margin-bottom: 15px;
}

.field label {
  display: block;
  margin-bottom: 5px;
}

.field input {
  width: 100%;
  padding: 10px;
  border-radius: 12px;
  border: 2px solid rgba(99, 102, 241, 0.2);
  background: rgba(255, 255, 255, 0.8);
  outline: none;
  transition: 0.3s;
}

.field input:focus {
  border-color: #6366f1;
}

/* 注音樣式 */
rt {
  font-size: 0.4em;
  color: #ff5555;
}

/* 漂浮動畫 */
@keyframes floating {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-10px); }
}

.floating {
  display: inline-block;
  animation: floating 3s ease-in-out infinite;
}

/* 手機響應式調整 */
@media (max-width: 768px) {
  .navbar {
    flex-direction: column;
    gap: 15px;
  }
  .data-section {
    grid-template-columns: 1fr;
  }
  .time-value {
    font-size: 3rem;
  }
}
</style>
