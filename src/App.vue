<template>
  <div class="app">
    <h1>Список задач</h1>

    <div class="input-row">
      <input v-model="inputText" type="text" placeholder="Введите задачу" />
      <button @click="addTask">Добавить</button>
    </div>

    <div class="filters">
      <button @click="filter = 'all'" :class="{ active: filter === 'all' }">Все</button>
      <button @click="filter = 'active'" :class="{ active: filter === 'active' }">Активные</button>
      <button @click="filter = 'done'" :class="{ active: filter === 'done' }">Выполненные</button>
    </div>

    <ul>
      <li v-for="task in filteredTasks" :key="task.id">
        <input type="checkbox" v-model="task.done" />
        <span :style="task.done ? 'text-decoration: line-through; color: #aaa' : ''">{{ task.text }}</span>
        <button class="delete-btn" @click="deleteTask(task.id)">✕</button>
      </li>
    </ul>

    <p class="counter">Активных задач: {{ tasks.filter(t => !t.done).length }}</p>
  </div>
</template>


<script setup>
import { ref, computed, watch } from 'vue'
const inputText = ref('')
const filter = ref('all')

// загружаю задачи из localStorage, если они там есть
const saved = localStorage.getItem('tasks')
const tasks = ref(saved ? JSON.parse(saved) : [])

// слежу за изменениями и сохраняю
watch(tasks, () => {
  localStorage.setItem('tasks', JSON.stringify(tasks.value))
}, { deep: true })

const filteredTasks = computed(() => {
  if (filter.value === 'active') {
    return tasks.value.filter(t => !t.done)
  } else if (filter.value === 'done') {
    return tasks.value.filter(t => t.done)
  }
  return tasks.value
})

function addTask() {
  if (inputText.value == '') return
  tasks.value.push({
    id: Date.now(),
    text: inputText.value,
    done: false
  })
  inputText.value = ''
}

function deleteTask(id) {
  tasks.value = tasks.value.filter(t => t.id !== id)
}
</script>


<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
body {
  background: #ffffff;
  font-family: Arial, sans-serif;
}
.app {
  max-width: 600px;
  margin: 50px auto;
  background: #f5f2fc;
  border-radius: 14px;
  padding: 32px 28px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.233);
}
h1 {
  font-size: 22px;
  margin-bottom: 20px;
  color: #222;
}
.input-row {
  display: flex;
  gap: 8px;
  margin-bottom: 14px;
}
.input-row input {
  flex: 1;
  padding: 9px 14px;
  border: 1.5px solid #a8a8a8;
  border-radius: 14px;
  font-size: 14px;
  outline: none;
  transition: border-color 0.2s;
}
.input-row input:focus {
  border-color: #8e5bee;
}
.input-row button {
  padding: 9px 18px;
  background: #5ba7ee;
  color: white;
  border: none;
  border-radius: 14px;
  cursor: pointer;
  font-size: 14px;
  transition: background 0.2s;
}
.input-row button:hover {
  background: #4a7be0;
}
.filters {
  display: flex;
  gap: 6px;
  margin-bottom: 18px;
}
.filters button {
  padding: 5px 14px;
  border: 1.5px solid #ddd;
  border-radius: 14px;
  background: transparent;
  cursor: pointer;
  font-size: 13px;
  color: #555;
  transition: all 0.2s;
}
.filters button:hover {
  border-color: #5b8dee;
  color: #5b8dee;
}
.filters button.active {
  background: #5b8dee;
  color: white;
  border-color: #5b8dee;
}
ul {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 16px;
}
li {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 11px 14px;
  border: 1.5px solid #b1b1b1;
  border-radius: 14px;
  transition: border-color 0.15s;
}
li:hover {
  border-color: #c7d8fc;
}
li span {
  flex: 1;
  font-size: 14px;
}
.delete-btn {
  background: none;
  border: none;
  color: #ccc;
  cursor: pointer;
  font-size: 14px;
  padding: 2px 4px;
  transition: color 0.15s;
}
.delete-btn:hover {
  color: #e05555;
}
.counter {
  font-size: 13px;
  color: #999;
  text-align: right;
}
</style>