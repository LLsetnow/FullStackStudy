<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import axios from 'axios'

const value = ref('') // 创建一个响应式变量 value 初始值为空''
// 任务表
const list = ref([
  { value: '吃饭', isCompleted: true },
  { value: '睡觉', isCompleted: false },
  { value: '打豆豆', isCompleted: false },
])

// 黑白模式切换
const isDarkMode = ref(false)

function toggleTheme() {
  isDarkMode.value = !isDarkMode.value
}

function add() {
  list.value.push({
    value: value.value,
    isCompleted: false,
  })

  value.value = ''
}

function del(index, type) {
  if (type === 'active') {
    const activeIndex = list.value.findIndex(item => !item.isCompleted)
    const item = list.value.filter(item => !item.isCompleted)[index]
    const realIndex = list.value.indexOf(item)
    list.value.splice(realIndex, 1)
  } else {
    const completedIndex = list.value.findIndex(item => item.isCompleted)
    const item = list.value.filter(item => item.isCompleted)[index]
    const realIndex = list.value.indexOf(item)
    list.value.splice(realIndex, 1)
  }
}

// 鼠标轨迹动效
const trails = ref([])

function handleMouseMove(e) {
  trails.value.push({
    x: e.clientX,
    y: e.clientY,
    id: Date.now()
  })

  // 限制轨迹数量
  if (trails.value.length > 20) {
    trails.value.shift()
  }

  // 1秒后自动移除
  setTimeout(() => {
    trails.value = trails.value.filter(t => t.id !== trails.value[0]?.id)
  }, 1000)
}

onMounted(() => {
  window.addEventListener('mousemove', handleMouseMove)
})

onUnmounted(() => {
  window.removeEventListener('mousemove', handleMouseMove)
})
</script>
<template>
  <div class="background" :class="{ 'dark-mode': isDarkMode }">
    <!-- 鼠标轨迹动效 -->
    <div
      v-for="trail in trails"
      :key="trail.id"
      class="trail"
      :style="{ left: trail.x + 'px', top: trail.y + 'px' }"
    ></div>

    <!-- 黑白模式切换按钮 -->
    <div class="theme-toggle" @click="toggleTheme">
      {{ isDarkMode ? '☀️' : '🌙' }}
    </div>

    <div class="todo-app" :class="{ 'dark-mode': isDarkMode }">
      <div class="title">Todo App</div>

      <div class="todo-form">
        <input
          v-model="value"
          type="text"
          class="todo-input"
          placeholder="Add a todo"
        />
        <!-- 监听事件 表示点击这个div盒子时 执行 add函数 -->
        <div @click="add" class="todo-button">Add Todo</div>
      </div>

      <div class="todo-list">
        <!-- 未完成的任务 -->
        <div class="section-title">未完成的任务 ({{ list.filter(item => !item.isCompleted).length }})</div>
        <transition-group name="delete">
          <div
            v-for="(item, index) in list.filter(item => !item.isCompleted)"
            :key="index"
            :class="['item', { 'dark-mode': isDarkMode }]"
          >
            <div>
              <input v-model="item.isCompleted" type="checkbox" />
              <span class="name">{{ item.value }}</span>
            </div>

            <div @click="del(index, 'active')" class="del">删除</div>
          </div>
        </transition-group>

        <!-- 已完成的任务 -->
        <div class="section-title">已完成的任务 ({{ list.filter(item => item.isCompleted).length }})</div>
        <transition-group name="delete">
          <div
            v-for="(item, index) in list.filter(item => item.isCompleted)"
            :key="item.value"
            :class="['item', { 'dark-mode': isDarkMode }]"
          >
            <div>
              <input v-model="item.isCompleted" type="checkbox" />
              <span class="name">{{ item.value }}</span>
            </div>

            <div @click="del(index, 'completed')" class="del">删除</div>
          </div>
        </transition-group>
      </div>
    </div>
  </div>
</template>

<style scoped>
.background {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  overflow: hidden;
  transition: background 0.3s ease;
}

.background.dark-mode {
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
}

.trail {
  position: fixed;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.8);
  pointer-events: none;
  transform: translate(-50%, -50%);
  animation: trail-fade 1s ease-out forwards;
}

@keyframes trail-fade {
  0% {
    opacity: 0.8;
    transform: translate(-50%, -50%) scale(1);
  }
  100% {
    opacity: 0;
    transform: translate(-50%, -50%) scale(0);
  }
}

.theme-toggle {
  position: fixed;
  top: 20px;
  right: 20px;
  width: 50px;
  height: 50px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.2);
  backdrop-filter: blur(10px);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  cursor: pointer;
  z-index: 1000;
  transition: all 0.3s ease;
  user-select: none;
}

.theme-toggle:hover {
  background: rgba(255, 255, 255, 0.3);
  transform: scale(1.1);
}

.todo-app {
  position: relative;
  z-index: 1;
  box-sizing: border-box;
  margin: 20% auto;
  padding: 30px;
  width: 60%;
  max-height: 700px;
  background: #ffffff;
  border-radius: 20px;
  display: flex;
  flex-direction: column;
  transition: all 0.3s ease;
}

.todo-app.dark-mode {
  background: #2a2a4a;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5);
}

.title {
  text-align: center;
  font-size: 30px;
  font-weight: 700;
  transition: color 0.3s ease;
}

.dark-mode .title {
  color: #ffffff;
}

.todo-form {
  display: flex;
  justify-content: center;
  margin: 20px 0 30px 0;
}

.todo-button {
  width: 100px;
  height: 52px;
  border-radius: 0 20px 20px 0;

  text-align: center;
  background: linear-gradient(
    to right,
    rgb(113, 65, 168),
    rgba(44, 114, 251, 1)
  );
  color: #fff;
  line-height: 52px;
  cursor: pointer;
  font-size: 14px;
  user-select: none;
}

.todo-input {
  padding: 0px 15px 0px 15px;
  border-radius: 20px 0 0 20px;
  border: 1px solid #dfe1e5;
  outline: none;
  width: 60%;
  height: 50px;
  background: #ffffff;
  color: #333;
  transition: all 0.3s ease;
}

.dark-mode .todo-input {
  background: #3a3a5a;
  border-color: #4a4a6a;
  color: #ffffff;
}

.todo-list {
  flex: 1;
  overflow-y: auto;
  padding-right: 10px;
}

.todo-list::-webkit-scrollbar {
  width: 8px;
}

.todo-list::-webkit-scrollbar-track {
  background: #f1f1f1;
  border-radius: 4px;
}

.todo-list::-webkit-scrollbar-thumb {
  background: #888;
  border-radius: 4px;
}

.todo-list::-webkit-scrollbar-thumb:hover {
  background: #555;
}

.section-title {
  font-size: 16px;
  font-weight: 600;
  color: #666;
  margin: 20px 0 10px;
  padding: 0 30px;
  transition: color 0.3s ease;
}

.dark-mode .section-title {
  color: #aaa;
}

.item {
  box-sizing: border-box;
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 80%;
  height: 50px;
  margin: 8px auto;
  padding: 16px;
  border-radius: 20px;
  box-shadow: rgba(149, 157, 165, 0.2) 0px 8px 20px;
  background: #ffffff;
  transition: all 0.3s ease;
}

.item.dark-mode {
  background: #3a3a5a;
  box-shadow: rgba(0, 0, 0, 0.3) 0px 8px 20px;
}

.item .name {
  color: #333;
  transition: color 0.3s ease;
}

.item.dark-mode .name {
  color: #ffffff;
}

.del {
  color: red;
  transition: color 0.3s ease;
}

.dark-mode .del {
  color: #ff6b6b;
}

.completed {
  box-sizing: border-box;
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 80%;
  height: 50px;
  margin: 8px auto;
  padding: 16px;
  border-radius: 20px;
  box-shadow: rgba(149, 157, 165, 0.2) 0px 8px 20px;
  text-decoration: line-through;
  opacity: 0.4;
}

.delete-leave-active {
  transition: all 0.3s ease;
}

.delete-leave-to {
  opacity: 0;
  max-height: 0;
  margin: 0;
  padding: 0;
}

.delete-move {
  transition: transform 0.3s ease;
}
</style>
