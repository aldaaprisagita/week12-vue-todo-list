<template>
  <div class="container">
    <div class="card">
      <h2>To-Do List Vue</h2>

      <!-- Form Input -->
      <form @submit.prevent="addTask" class="form">
        <input v-model="newTask" type="text" placeholder="Masukkan tugas baru..." />
        <button type="submit">Tambah</button>
      </form>

      <!-- Pesan jika kosong -->
      <p v-if="tasks.length === 0" class="empty">Tidak ada tugas</p>

      <!-- List Tugas -->
      <ul>
        <transition-group name="fade" tag="div">
          <li v-for="(task, index) in tasks" :key="task.id" :class="{ completed: task.done }">
            <div class="task-text">
              <input type="checkbox" v-model="task.done" @change="taskDone(task)" />
              <span>{{ task.text }}</span>
            </div>
            <button @click="deleteTask(index)">Hapus</button>
          </li>
        </transition-group>
      </ul>
    </div>

    <!-- Toast notifications -->
    <div class="toast-container">
      <div v-for="(toast, index) in toasts" :key="index" :class="['toast', toast.type]">
        {{ toast.message }}
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const tasks = ref([])
const newTask = ref('')
const toasts = ref([])

// Fungsi tampilkan toast
const showToast = (message, type = 'info') => {
  toasts.value.push({ message, type })
  setTimeout(() => {
    toasts.value.shift()
  }, 2000)
}

// Tambah tugas baru
const addTask = () => {
  if (newTask.value.trim() === '') {
    showToast('Tugas tidak boleh kosong!', 'error')
    return
  }
  tasks.value.push({
    id: Date.now(),
    text: newTask.value,
    done: false,
  })
  newTask.value = ''
  showToast('Tugas berhasil ditambahkan!', 'success')
}

// Hapus tugas
const deleteTask = (index) => {
  const confirmed = confirm(`Apakah kamu yakin ingin menghapus tugas "${tasks.value[index].text}"?`)
  if (confirmed) {
    tasks.value.splice(index, 1)
    showToast('Tugas berhasil dihapus!', 'info')
  }
}

// Tugas selesai
const taskDone = (task) => {
  if (task.done) {
    showToast(`Tugas "${task.text}" selesai!`, 'warning')
  }
}
</script>

<style>
body {
  font-family: Arial, sans-serif;
  background-color: #f4f4f4;
  margin: 0;
}

.container {
  display: flex;
  justify-content: center;
  align-items: flex-start;
  min-height: 100vh;
  padding: 2rem 1rem;
  position: relative;
}

.card {
  background: #fff;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
  width: 100%;
  max-width: 450px;
}

h2 {
  text-align: center;
  margin-bottom: 1.5rem;
  color: #333;
}

.form {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

input[type='text'] {
  flex: 1;
  padding: 0.5rem;
  border-radius: 6px;
  border: 1px solid #ccc;
  transition: 0.2s;
}

input[type='text']:focus {
  outline: none;
  border-color: #42b883;
  box-shadow: 0 0 8px rgba(66, 184, 131, 0.5);
}

button {
  padding: 0.5rem 1rem;
  border-radius: 6px;
  border: none;
  cursor: pointer;
  color: #fff;
  font-weight: bold;
  transition:
    transform 0.2s,
    box-shadow 0.2s;
  background: linear-gradient(45deg, #42b883, #38a1db);
}

button:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 10px rgba(0, 0, 0, 0.15);
}

ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #e8f5e9;
  padding: 0.5rem 1rem;
  margin-bottom: 0.5rem;
  border-radius: 6px;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
}

.task-text {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

li.completed {
  background-color: #d1ffd6;
  text-decoration: line-through;
  color: #4caf50;
}

li button {
  background: linear-gradient(45deg, #e53935, #d32f2f);
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
}

li button:hover {
  transform: translateY(-1px);
  box-shadow: 0 3px 6px rgba(0, 0, 0, 0.1);
}

.empty {
  text-align: center;
  color: #aaa;
  margin-bottom: 1rem;
}

/* Animasi masuk tugas baru */
.fade-enter-active,
.fade-leave-active {
  transition: all 0.4s ease;
}
.fade-enter-from {
  opacity: 0;
  transform: translateY(-10px);
}
.fade-enter-to {
  opacity: 1;
  transform: translateY(0);
}
.fade-leave-from {
  opacity: 1;
  transform: translateY(0);
}
.fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

/* Toast Notification */
.toast-container {
  position: fixed;
  top: 1rem;
  right: 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  z-index: 9999;
}

.toast {
  padding: 0.75rem 1rem;
  border-radius: 6px;
  color: #fff;
  font-weight: bold;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);
  opacity: 0.95;
  animation: slideIn 0.5s ease;
}

.toast.success {
  background: #4caf50;
}
.toast.error {
  background: #f44336;
}
.toast.info {
  background: #2196f3;
}
.toast.warning {
  background: #ff9800;
}

@keyframes slideIn {
  from {
    transform: translateX(100%);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 0.95;
  }
}
</style>
