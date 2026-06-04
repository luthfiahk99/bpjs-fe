<script setup>

import { ref, onMounted, computed } from "vue";
import api from "./services/api";

const activeTab = ref("input");

onMounted(() => {
  getData();
  getReport();
});

const customerName = ref("");
const customers = ref([]);
const reports = ref([]);

const totalCustomers = computed(() => customers.value.length);

const totalSuccess = computed(() =>
  customers.value.filter(
    x => x.StatusProcess === "SUCCESS"
  ).length
);

const totalPending = computed(() =>
  customers.value.filter(
    x => x.StatusProcess === "PENDING"
  ).length
);

const formatDate = (date) => {
  return new Date(date)
    .toLocaleString();
};

const saveData = async () => {
  try {
      await api.post("/input", {
        customerName: customerName.value
      });
      alert("Data saved");
      customerName.value = "";
      await getData();
      await getReport();
  } catch (error) {
      console.error(error);
      alert("Error");
  }
};

const getData = async () => {
  try {
      const result = await api.get("/input");
      customers.value = result.data;
  } catch (error) {
      console.error(error);
  }
};

const runJob = async () => {
  try {
    const result = await api.post("/run-job");
    alert(
      `Success: ${result.data.totalSuccess}/nPending: ${result.data.totalPending}`
    );
    await getData();
    await getReport();
  } catch (error) {
    console.error(error);
  }
};

const getReport = async () => {
  try {
    const result = await api.get("/report");
    reports.value = result.data;
  } catch (error) {
    console.error(error);
  }
};

</script>

<template>
  <div class="container">
    <h1>BPJS Batch Processing Dashboard</h1>
    <div class="cards">
      <div class="card">
        <h3>Total Data</h3>
        <p>{{ totalCustomers }}</p>
      </div>
      <div class="card">
        <h3>Success</h3>
        <p>{{ totalSuccess }}</p>
      </div>
      <div class="card">
        <h3>Pending</h3>
        <p>{{ totalPending }}</p>
      </div>
    </div>

    <div class="tabs">

  <button
    class="tab-btn"
    :class="{ active: activeTab === 'input' }"
    @click="activeTab = 'input'"
  >
    Input Data
  </button>

  <button
    class="tab-btn"
    :class="{ active: activeTab === 'history' }"
    @click="activeTab = 'history'"
  >
    Job History
  </button>

</div>

    
<div v-if="activeTab === 'input'">

    <h2>Input Data</h2>

    <div class="input-section">
      <input v-model="customerName" placeholder="Customer Name"/>
      <button @click="saveData">Save</button>
      <button @click="runJob">Run Job</button>
    </div>

    <table>
      <thead>
        <tr>
          <th>No</th>
          <th>Name</th>
          <th>Status</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(item, index)  in customers" :key="item.InputID">
          <td>{{ index + 1 }}</td>
          <td>{{ item.CustomerName }}</td>
          <td>{{ item.StatusProcess }}</td>
        </tr>
      </tbody>
    </table>
</div>

<div v-if="activeTab === 'history'">
    <h2>Job History</h2>
    <table>
      <thead>
        <tr>
          <th>No</th>
          <th>Process Date</th>
          <th>Total Input</th>
          <th>Success</th>
          <th>Pending</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(item, index)  in reports" :key="item.JobID">
          <td>{{ index + 1 }}</td>
          <td>{{ formatDate(item.ProcessDate) }}</td>
          <td>{{ item.TotalInput }}</td>
          <td>{{ item.TotalSuccess }}</td>
          <td>{{ item.TotalPending }}</td>
        </tr>
      </tbody>
    </table>
    </div>
  </div>
</template>

<style>

body{
  margin:0;
  font-family:Arial, sans-serif;
}

.container{
  padding:30px;
}

.cards{
  display:flex;
  gap:20px;
  margin-bottom:20px;
}

.card{
  background:#f5f5f5;
  padding:20px;
  border-radius:8px;
  min-width:180px;
}

.card p{
  font-size:28px;
  font-weight:bold;
}

.input-section{
  display:flex;
  gap:10px;
  margin-bottom:20px;
}

input{
  padding:10px;
  width:250px;
}

button{
  padding:10px 20px;
  cursor:pointer;
}

table{
  width:100%;
  border-collapse:collapse;
}

th,
td{
  border:1px solid #ddd;
  padding:10px;
}

th{
  background:#f0f0f0;
}

.tabs{
  display:flex;
  gap:10px;
  margin-bottom:20px;
}

.tab-btn{
  padding:10px 20px;
  border:none;
  cursor:pointer;
  border-radius:6px;
}

.tab-btn:hover{
  opacity:0.8;
}

.tab-btn.active{
  background:#2563eb;
  color:white;
}

</style>