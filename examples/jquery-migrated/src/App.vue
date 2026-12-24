<script setup>
import { ref, computed, watch, nextTick, onMounted, onUnmounted } from 'vue'

const STORAGE_KEY = 'todos-jquery'

// В оригинале store() возвращал [], задачи не сохранялись.
// Сохранение добавлено по спецификации TodoMVC.
function load() {
  try {
    return JSON.parse(localStorage.getItem(STORAGE_KEY)) || []
  } catch {
    return []
  }
}

const todos = ref(load())
const filter = ref('all')
const editingId = ref(null)
const newInput = ref(null)
let abortEdit = false

watch(todos, value => localStorage.setItem(STORAGE_KEY, JSON.stringify(value)), { deep: true })

const active = computed(() => todos.value.filter(t => !t.completed))
const completedCount = computed(() => todos.value.length - active.value.length)
const visible = computed(() => {
  if (filter.value === 'active') return active.value
  if (filter.value === 'completed') return todos.value.filter(t => t.completed)
  return todos.value
})

// Как и в оригинале, после каждого действия фокус возвращается в поле ввода
const focusNew = () => nextTick(() => newInput.value.focus())

function create(e) {
  const title = e.target.value.trim()
  if (!title) return
  todos.value.push({ id: crypto.randomUUID(), title, completed: false })
  e.target.value = ''
  focusNew()
}

function toggle(todo) {
  todo.completed = !todo.completed
  focusNew()
}

function toggleAll(e) {
  todos.value.forEach(t => (t.completed = e.target.checked))
  focusNew()
}

function destroy(todo) {
  todos.value = todos.value.filter(t => t.id !== todo.id)
  focusNew()
}

function clearCompleted() {
  todos.value = active.value
  filter.value = 'all' // адрес не меняется, как в оригинале
  focusNew()
}

async function edit(todo, e) {
  const input = e.target.closest('li').querySelector('.edit')
  editingId.value = todo.id
  await nextTick()
  input.value = todo.title
  input.focus()
}

function update(todo, e) {
  const title = e.target.value.trim()
  const aborted = abortEdit
  abortEdit = false
  editingId.value = null
  if (!title) return destroy(todo)
  if (!aborted) todo.title = title
  focusNew()
}

function cancel(e) {
  abortEdit = true
  e.target.blur()
}

function route() {
  filter.value = location.hash.replace(/^#\//, '') || 'all'
  focusNew()
}

onMounted(() => {
  window.addEventListener('hashchange', route)
  if (!location.hash) location.hash = '#/all'
  route()
  const ready = document.createElement('div')
  ready.id = 'appIsReady'
  document.body.appendChild(ready)
})
onUnmounted(() => window.removeEventListener('hashchange', route))
</script>

<template>
  <section id="todoapp" class="todoapp">
    <header id="header" class="header">
      <h1>todos</h1>
      <input id="new-todo" ref="newInput" class="new-todo" placeholder="What needs to be done?"
             autofocus @keyup.enter="create">
    </header>
    <main v-show="visible.length" id="main" class="main">
      <div class="toggle-all-container">
        <input id="toggle-all" class="toggle-all" type="checkbox"
               :checked="!active.length" @change="toggleAll">
        <label for="toggle-all">Mark all as complete</label>
      </div>
      <ul id="todo-list" class="todo-list">
        <li v-for="todo in visible" :key="todo.id" :data-id="todo.id"
            :class="{ completed: todo.completed, editing: editingId === todo.id }">
          <div class="view">
            <input class="toggle" type="checkbox" :checked="todo.completed" @change="toggle(todo)">
            <label @dblclick="edit(todo, $event)">{{ todo.title }}</label>
            <button class="destroy" @click="destroy(todo)"></button>
          </div>
          <input class="edit" :value="todo.title" @keyup.enter="$event.target.blur()"
                 @keyup.esc="cancel" @blur="update(todo, $event)">
        </li>
      </ul>
    </main>
    <footer v-show="todos.length" id="footer" class="footer">
      <span id="todo-count" class="todo-count">
        <strong>{{ active.length }}</strong> {{ active.length === 1 ? 'item' : 'items' }} left
      </span>
      <ul id="filters" class="filters">
        <li v-for="name in ['all', 'active', 'completed']" :key="name">
          <a :class="{ selected: filter === name }" :href="'#/' + name">
            {{ name[0].toUpperCase() + name.slice(1) }}
          </a>
        </li>
      </ul>
      <button v-if="completedCount" class="clear-completed" @click="clearCompleted">Clear completed</button>
    </footer>
  </section>
  <footer id="info" class="info">
    <p>Double-click to edit a todo</p>
    <p>Created by <a href="http://sindresorhus.com">Sindre Sorhus</a></p>
    <p>Updated by the TodoMVC Team</p>
    <p>Part of <a href="http://todomvc.com">TodoMVC</a></p>
  </footer>
</template>
