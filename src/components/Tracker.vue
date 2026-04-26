<script setup>
import { ref } from 'vue'

const busNumber = ref('')
const busData = ref(null)

const stats = ref({
  total: 12,
  active: 9,
  delayed: 3
})

const buses = [
  { number: '101', route: 'Delhi → Noida', location: 'Akshardham', status: 'On Time' },
  { number: '202', route: 'Delhi → Gurgaon', location: 'AIIMS', status: 'Delayed' },
  { number: '303', route: 'Delhi → Faridabad', location: 'Badarpur', status: 'On Time' }
]

const searchBus = () => {
  busData.value = buses.find(b => b.number === busNumber.value)
}
</script>

<template>
  <div class="dashboard">

    <!-- Sidebar -->
    <aside class="sidebar">
      <h2>🚌 Tracker</h2>
      <ul>
        <li class="active">Dashboard</li>
        <li>Buses</li>
        <li>Routes</li>
        <li>Settings</li>
      </ul>
    </aside>

    <!-- Main Content -->
    <main class="main">

      <!-- Top Stats -->
      <div class="stats">
        <div class="card">
          <h3>Total Buses</h3>
          <p>{{ stats.total }}</p>
        </div>
        <div class="card">
          <h3>Active</h3>
          <p>{{ stats.active }}</p>
        </div>
        <div class="card">
          <h3>Delayed</h3>
          <p>{{ stats.delayed }}</p>
        </div>
      </div>

      <!-- Search Panel -->
      <div class="search-panel card">
        <h3>Track Bus</h3>
        <div class="search-box">
          <input v-model="busNumber" placeholder="Enter Bus Number" />
          <button @click="searchBus">Search</button>
        </div>

        <div v-if="busData" class="result">
          <p><strong>Bus:</strong> {{ busData.number }}</p>
          <p><strong>Route:</strong> {{ busData.route }}</p>
          <p><strong>Location:</strong> {{ busData.location }}</p>
          <p><strong>Status:</strong> {{ busData.status }}</p>
        </div>
      </div>

      <!-- Bus List -->
      <div class="table card">
        <h3>All Buses</h3>
        <table>
          <thead>
            <tr>
              <th>Bus</th>
              <th>Route</th>
              <th>Location</th>
              <th>Status</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="bus in buses" :key="bus.number">
              <td>{{ bus.number }}</td>
              <td>{{ bus.route }}</td>
              <td>{{ bus.location }}</td>
              <td :class="bus.status === 'Delayed' ? 'delayed' : 'ontime'">
                {{ bus.status }}
              </td>
            </tr>
          </tbody>
        </table>
      </div>

    </main>
  </div>
</template>

<style scoped>
.dashboard {
  display: flex;
  height: 100vh;
  font-family: Arial, sans-serif;
}

/* Sidebar */
.sidebar {
  width: 220px;
  background: #1e293b;
  color: white;
  padding: 20px;
}

.sidebar h2 {
  margin-bottom: 20px;
}

.sidebar ul {
  list-style: none;
  padding: 0;
}

.sidebar li {
  padding: 10px;
  cursor: pointer;
  border-radius: 6px;
}

.sidebar li:hover,
.sidebar .active {
  background: #334155;
}

/* Main */
.main {
  flex: 1;
  padding: 20px;
  background: #f1f5f9;
  overflow-y: auto;
}

/* Cards */
.card {
  background: white;
  padding: 15px;
  border-radius: 10px;
  margin-bottom: 20px;
}

/* Stats */
.stats {
  display: flex;
  gap: 15px;
}

.stats .card {
  flex: 1;
  text-align: center;
}

/* Search */
.search-box {
  display: flex;
  gap: 10px;
  margin-top: 10px;
}

input {
  padding: 8px;
  flex: 1;
}

button {
  padding: 8px 12px;
  background: #42b883;
  color: white;
  border: none;
  cursor: pointer;
}

/* Table */
table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 10px;
}

th, td {
  padding: 10px;
  border-bottom: 1px solid #ddd;
}

.delayed {
  color: red;
}

.ontime {
  color: green;
}
</style>