<script setup>
import { ref } from 'vue'

const newTodo = ref('')
const todos = ref([
  { id: 1, text: '完成云计算PaaS作业', done: false },
  { id: 2, text: '部署到阿里云SAE', done: false },
  { id: 3, text: '部署到AWS Amplify', done: false }
])

function addTodo() {
  if (newTodo.value.trim()) {
    todos.value.push({
      id: Date.now(),
      text: newTodo.value,
      done: false
    })
    newTodo.value = ''
  }
}

function deleteTodo(id) {
  todos.value = todos.value.filter(todo => todo.id !== id)
}

function toggleDone(id) {
  const todo = todos.value.find(todo => todo.id === id)
  if (todo) todo.done = !todo.done
}
</script>

<template>
  <div style="max-width: 600px; margin: 50px auto; padding: 20px;">
    <h1 style="text-align: center; color: #42b883;">📝 我的待办清单</h1>
    
    <div style="display: flex; gap: 10px; margin: 20px 0;">
      <input 
        v-model="newTodo" 
        @keyup.enter="addTodo"
        placeholder="输入新的待办事项，按回车添加"
        style="flex: 1; padding: 12px; border: 2px solid #42b883; border-radius: 8px; font-size: 16px;"
      >
      <button 
        @click="addTodo"
        style="padding: 12px 24px; background: #42b883; color: white; border: none; border-radius: 8px; cursor: pointer; font-size: 16px;"
      >
        添加
      </button>
    </div>

    <div style="background: #f5f5f5; padding: 20px; border-radius: 8px;">
      <div 
        v-for="todo in todos" 
        :key="todo.id"
        style="display: flex; align-items: center; gap: 12px; padding: 12px; margin: 8px 0; background: white; border-radius: 8px;"
      >
        <input 
          type="checkbox" 
          :checked="todo.done"
          @change="toggleDone(todo.id)"
          style="width: 20px; height: 20px; cursor: pointer;"
        >
        <span 
          :style="{ 
            flex: 1, 
            fontSize: '18px',
            textDecoration: todo.done ? 'line-through' : 'none',
            color: todo.done ? '#999' : '#333'
          }"
        >
          {{ todo.text }}
        </span>
        <button 
          @click="deleteTodo(todo.id)"
          style="padding: 6px 12px; background: #ff4444; color: white; border: none; border-radius: 4px; cursor: pointer;"
        >
          删除
        </button>
      </div>

      <div v-if="todos.length === 0" style="text-align: center; color: #999; padding: 20px;">
        暂无待办事项，添加一个吧！
      </div>
    </div>

    <div style="text-align: center; margin-top: 20px; color: #666;">
      已完成 {{ todos.filter(t => t.done).length }} / {{ todos.length }} 项
    </div>
  </div>
</template>
