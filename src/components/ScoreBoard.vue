<script setup>
import { ref } from 'vue'
import { NInput, NButton } from 'naive-ui'

// 参与人员列表
const participants = ref([])
// 姓名输入
const nameInput = ref('')
// 是否已确认开始
const gameStarted = ref(false)
// 各人员得分
const scores = ref({})

const addParticipant = () => {
  const name = nameInput.value.trim()
  if (name && !participants.value.includes(name)) {
    participants.value.push(name)
    nameInput.value = ''
  }
}

const startGame = () => {
  if (participants.value.length > 0) {
    gameStarted.value = true
    scores.value = Object.fromEntries(
      participants.value.map(name => [name, 0])
    )
  }
}

const addScore = (name) => {
  scores.value[name] = (scores.value[name] || 0) + 1
}

const resetGame = () => {
  gameStarted.value = false
  participants.value = []
  scores.value = {}
  nameInput.value = ''
}
</script>

<template>
  <div class="score-board-app">
    <!-- 录入阶段 -->
    <template v-if="!gameStarted">
      <div class="input-section">
        <h1 class="title">比分牌</h1>
        <p class="subtitle">录入参与比赛人员</p>
        <div class="input-row">
          <NInput
            v-model:value="nameInput"
            placeholder="输入姓名"
            clearable
            size="large"
            class="name-input"
            @keyup.enter="addParticipant"
          />
          <NButton type="primary" size="large" @click="addParticipant">
            添加
          </NButton>
        </div>
        <div v-if="participants.length > 0" class="participants-preview">
          <p class="label">已添加：{{ participants.join('、') }}</p>
          <NButton type="primary" size="large" strong @click="startGame">
            确认开始
          </NButton>
        </div>
      </div>
    </template>

    <!-- 比分展示阶段 -->
    <template v-else>
      <div class="game-section">
        <div class="header-row">
          <h1 class="title">比分牌</h1>
          <NButton quaternary size="small" @click="resetGame">
            重新录入
          </NButton>
        </div>
        <div class="players-grid">
          <div
            v-for="name in participants"
            :key="name"
            class="player-column"
          >
            <!-- 名字牌 - 白色背景 -->
            <div class="name-card">
              {{ name }}
            </div>
            <!-- 比分牌 - 山蓝色 -->
            <div
              class="score-card"
              @click="addScore(name)"
            >
              {{ scores[name] ?? 0 }}
            </div>
          </div>
        </div>
      </div>
    </template>
  </div>
</template>

<style scoped>
.score-board-app {
  max-width: 900px;
  margin: 0 auto;
}

.title {
  font-size: 2rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
  color: #fff;
}

.subtitle {
  color: #999;
  margin-bottom: 2rem;
}

.input-section {
  text-align: center;
}

.input-row {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-bottom: 1.5rem;
}

.name-input {
  width: 240px;
}

.name-input :deep(.n-input__input-el) {
  background: #1a1a1a !important;
  color: #fff;
}

.participants-preview {
  margin-top: 2rem;
}

.participants-preview .label {
  color: #ccc;
  margin-bottom: 1rem;
  font-size: 0.95rem;
}

/* 游戏阶段 */
.game-section {
  width: 100%;
}

.header-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
}

.players-grid {
  display: flex;
  gap: 2rem;
  flex-wrap: wrap;
  justify-content: center;
}

.player-column {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
  min-width: 120px;
}

/* 名字牌 - 白色背景 */
.name-card {
  background: #ffffff;
  color: #1a1a1a;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-size: 1.1rem;
  font-weight: 600;
  min-width: 100px;
  text-align: center;
  box-shadow: 0 2px 8px rgba(255, 255, 255, 0.1);
}

/* 比分牌 - 山蓝色 */
.score-card {
  background: var(--mountain-blue);
  color: #fff;
  padding: 1.5rem 2rem;
  border-radius: 12px;
  font-size: 2.5rem;
  font-weight: 700;
  min-width: 100px;
  text-align: center;
  cursor: pointer;
  transition: background 0.2s, transform 0.1s;
  box-shadow: 0 4px 12px rgba(91, 154, 160, 0.3);
}

.score-card:hover {
  background: var(--mountain-blue-hover);
}

.score-card:active {
  transform: scale(0.98);
}

/* iPad 端 768px - 1024px */
@media (min-width: 768px) and (max-width: 1024px) {
  .score-board-app {
    max-width: 100%;
  }

  .title {
    font-size: 1.75rem;
  }

  .input-row {
    flex-direction: row;
    gap: 0.75rem;
  }

  .name-input {
    width: 200px;
  }

  .players-grid {
    gap: 1.5rem;
  }

  .player-column {
    min-width: 100px;
  }

  .name-card {
    padding: 0.6rem 1.2rem;
    font-size: 1rem;
    min-width: 90px;
  }

  .score-card {
    padding: 1.2rem 1.5rem;
    font-size: 2rem;
    min-width: 90px;
  }
}

/* 手机端 480px - 767px */
@media (min-width: 480px) and (max-width: 767px) {
  .score-board-app {
    max-width: 100%;
  }

  .title {
    font-size: 1.5rem;
  }

  .subtitle {
    margin-bottom: 1.5rem;
    font-size: 0.9rem;
  }

  .input-row {
    flex-direction: column;
    align-items: stretch;
    gap: 0.75rem;
    margin-bottom: 1rem;
  }

  .name-input {
    width: 100%;
  }

  .participants-preview .label {
    font-size: 0.85rem;
    word-break: break-all;
    line-height: 1.5;
  }

  .header-row {
    margin-bottom: 1.5rem;
  }

  .players-grid {
    gap: 1.25rem;
    padding: 0 0.5rem;
    display: grid;
    grid-template-columns: repeat(2, 1fr);
  }

  .player-column {
    min-width: 0;
    gap: 0.75rem;
  }

  .name-card {
    padding: 0.5rem 1rem;
    font-size: 0.95rem;
    min-width: 80px;
    border-radius: 6px;
  }

  .score-card {
    padding: 1rem 1.25rem;
    font-size: 1.75rem;
    min-width: 80px;
    border-radius: 10px;
  }
}

/* 手机端小屏 < 480px */
@media (max-width: 479px) {
  .score-board-app {
    max-width: 100%;
  }

  .title {
    font-size: 1.35rem;
    margin-bottom: 0.25rem;
  }

  .subtitle {
    margin-bottom: 1.25rem;
    font-size: 0.85rem;
  }

  .input-row {
    flex-direction: column;
    align-items: stretch;
    gap: 0.6rem;
    margin-bottom: 1rem;
  }

  .name-input {
    width: 100%;
  }

  .name-input :deep(.n-input),
  .name-input :deep(.n-input__input-el) {
    font-size: 16px !important; /* 防止 iOS 输入时页面缩放 */
  }

  .participants-preview {
    margin-top: 1.5rem;
  }

  .participants-preview .label {
    font-size: 0.8rem;
    word-break: break-all;
    line-height: 1.6;
    padding: 0 0.5rem;
  }

  .header-row {
    margin-bottom: 1.25rem;
    gap: 0.5rem;
  }

  .header-row .title {
    font-size: 1.2rem;
  }

  .players-grid {
    gap: 1rem;
    padding: 0;
    display: grid;
    grid-template-columns: repeat(2, 1fr);
  }

  .player-column {
    min-width: 0;
    gap: 0.6rem;
  }

  .name-card {
    padding: 0.5rem 0.75rem;
    font-size: 0.9rem;
    min-width: 0;
    width: 100%;
    border-radius: 6px;
  }

  .score-card {
    padding: 1rem 1rem;
    font-size: 1.6rem;
    min-width: 0;
    width: 100%;
    border-radius: 10px;
  }
}
</style>
