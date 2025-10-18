<template>
  <main class="todo-app">
    <section class="todo-card">
      <header class="todo-header">
        <h1>Vue TODO 应用</h1>
        <p>记录、整理并完成你的每一项待办任务。</p>
      </header>

      <form class="todo-form" @submit.prevent="addTodo">
        <input
          v-model="newTodo"
          type="text"
          class="todo-input"
          placeholder="添加新的待办事项..."
          aria-label="添加新的待办事项"
        />
        <button class="todo-submit" type="submit" :disabled="isAddDisabled">
          添加
        </button>
      </form>

      <section v-if="hasTodos" class="todo-body">
        <div class="todo-toolbar">
          <span class="todo-counter">
            剩余 <strong>{{ remainingCount }}</strong> 项任务
          </span>
          <div class="todo-filters" role="tablist" aria-label="任务筛选">
            <button
              v-for="option in filters"
              :key="option.value"
              class="todo-filter-button"
              :class="{ active: filter === option.value }"
              type="button"
              role="tab"
              :aria-selected="filter === option.value"
              @click="setFilter(option.value)"
            >
              {{ option.label }}
            </button>
          </div>
          <button
            v-if="completedCount"
            class="todo-clear"
            type="button"
            @click="clearCompleted"
          >
            清除已完成 ({{ completedCount }})
          </button>
        </div>

        <ul v-if="filteredTodos.length" class="todo-list">
          <li v-for="todo in filteredTodos" :key="todo.id" class="todo-item">
            <label class="todo-item-content">
              <input
                v-model="todo.completed"
                type="checkbox"
                class="todo-checkbox"
                :aria-label="`切换 ${todo.text} 的完成状态`"
              />
              <span :class="{ completed: todo.completed }">{{ todo.text }}</span>
            </label>
            <button
              class="todo-delete"
              type="button"
              :aria-label="`删除 ${todo.text}`"
              @click="removeTodo(todo.id)"
            >
              删除
            </button>
          </li>
        </ul>
        <p v-else class="todo-empty-filter">暂无符合筛选条件的待办事项。</p>
      </section>

      <p v-else class="todo-empty">开始添加你的第一条待办吧！</p>
    </section>
  </main>
</template>

<script setup>
import { computed, onMounted, ref, watch } from 'vue'

const STORAGE_KEY = 'vue-todo-app-todos'

const newTodo = ref('')
const filter = ref('all')
const todos = ref([])

const filters = [
  { value: 'all', label: '全部' },
  { value: 'active', label: '进行中' },
  { value: 'completed', label: '已完成' },
]

const hasTodos = computed(() => todos.value.length > 0)
const filteredTodos = computed(() => {
  switch (filter.value) {
    case 'active':
      return todos.value.filter((todo) => !todo.completed)
    case 'completed':
      return todos.value.filter((todo) => todo.completed)
    default:
      return todos.value
  }
})
const remainingCount = computed(() => todos.value.filter((todo) => !todo.completed).length)
const completedCount = computed(() => todos.value.filter((todo) => todo.completed).length)
const isAddDisabled = computed(() => newTodo.value.trim().length === 0)

const createId = () => {
  if (typeof crypto !== 'undefined' && crypto.randomUUID) {
    return crypto.randomUUID()
  }
  return `${Date.now()}-${Math.random().toString(16).slice(2)}`
}

const addTodo = () => {
  const text = newTodo.value.trim()
  if (!text) return

  todos.value = [
    {
      id: createId(),
      text,
      completed: false,
    },
    ...todos.value,
  ]
  newTodo.value = ''
}

const removeTodo = (id) => {
  todos.value = todos.value.filter((todo) => todo.id !== id)
}

const clearCompleted = () => {
  todos.value = todos.value.filter((todo) => !todo.completed)
}

const setFilter = (value) => {
  filter.value = value
}

onMounted(() => {
  const saved = localStorage.getItem(STORAGE_KEY)
  if (saved) {
    try {
      const parsed = JSON.parse(saved)
      if (Array.isArray(parsed)) {
        todos.value = parsed.map((item) => ({
          id: item.id ?? createId(),
          text: String(item.text ?? ''),
          completed: Boolean(item.completed),
        }))
      }
    } catch (error) {
      console.error('Failed to parse saved todos:', error)
    }
  }
})

watch(
  todos,
  (value) => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(value))
  },
  { deep: true }
)
</script>

<style scoped>
.todo-app {
  width: 100%;
  max-width: 640px;
}

.todo-card {
  background: white;
  border-radius: 24px;
  box-shadow: 0 20px 45px rgba(15, 30, 70, 0.08);
  padding: 2.5rem clamp(1.5rem, 4vw, 2.75rem);
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.todo-header h1 {
  margin: 0;
  font-size: clamp(1.5rem, 4vw, 2.5rem);
  letter-spacing: 0.02em;
  color: #1f2933;
}

.todo-header p {
  margin: 0.3rem 0 0;
  color: #667085;
}

.todo-form {
  display: flex;
  gap: 0.75rem;
  align-items: center;
}

.todo-input {
  flex: 1;
  padding: 0.85rem 1.1rem;
  border: 1px solid #d0d5dd;
  border-radius: 12px;
  font-size: 1rem;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.todo-input:focus {
  outline: none;
  border-color: #4867ff;
  box-shadow: 0 0 0 4px rgba(72, 103, 255, 0.15);
}

.todo-submit {
  padding: 0.85rem 1.6rem;
  border: none;
  border-radius: 12px;
  background: linear-gradient(135deg, #4867ff, #8c5bff);
  color: white;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.todo-submit:disabled {
  cursor: not-allowed;
  opacity: 0.6;
  box-shadow: none;
}

.todo-submit:not(:disabled):hover {
  transform: translateY(-1px);
  box-shadow: 0 12px 24px rgba(72, 103, 255, 0.28);
}

.todo-body {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.todo-toolbar {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.todo-counter {
  color: #475467;
  font-size: 0.95rem;
}

.todo-counter strong {
  color: #1f2933;
}

.todo-filters {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.todo-filter-button {
  padding: 0.5rem 0.9rem;
  border-radius: 999px;
  border: 1px solid #d0d5dd;
  background: transparent;
  color: #475467;
  cursor: pointer;
  transition: background 0.2s ease, color 0.2s ease, border-color 0.2s ease;
}

.todo-filter-button.active {
  border-color: transparent;
  background: #edf0ff;
  color: #2f3fb0;
  font-weight: 600;
}

.todo-clear {
  align-self: flex-start;
  padding: 0.5rem 0.9rem;
  border-radius: 10px;
  border: none;
  background: #fef3f2;
  color: #d92d20;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
}

.todo-clear:hover {
  background: #fee4e2;
}

.todo-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.todo-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.85rem 1rem;
  border-radius: 14px;
  background: #f8f9fe;
  border: 1px solid transparent;
  transition: border-color 0.2s ease, transform 0.2s ease, background 0.2s ease;
}

.todo-item:hover {
  border-color: #dfe4ff;
  transform: translateY(-1px);
  background: #f1f3ff;
}

.todo-item-content {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  color: #1f2933;
  font-weight: 500;
}

.todo-checkbox {
  width: 1.1rem;
  height: 1.1rem;
  accent-color: #4867ff;
}

.todo-item-content span.completed {
  text-decoration: line-through;
  color: #98a2b3;
}

.todo-delete {
  border: none;
  background: transparent;
  color: #98a2b3;
  font-weight: 600;
  cursor: pointer;
  transition: color 0.2s ease;
}

.todo-delete:hover {
  color: #ef4444;
}

.todo-empty,
.todo-empty-filter {
  margin: 0;
  text-align: center;
  color: #98a2b3;
}

@media (min-width: 640px) {
  .todo-toolbar {
    flex-direction: row;
    align-items: center;
    justify-content: space-between;
  }

  .todo-filters {
    justify-content: center;
  }
}
</style>
