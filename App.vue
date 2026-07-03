<template>
  <div class="container">
    <h2>Vue.js To-Do List</h2>

    <input
      v-model="newTask"
      placeholder="Enter a task"
      @keyup.enter="addTask"
    />

    <button @click="addTask">Add Task</button>

    <ul>
      <li v-for="(task, index) in tasks" :key="index">
        {{ task }}
        <button @click="removeTask(index)">Delete</button>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  name: "App",

  data() {
    return {
      newTask: "",
      tasks: []
    };
  },

  methods: {
    addTask() {
      if (this.newTask.trim() !== "") {
        this.tasks.push(this.newTask);
        this.newTask = "";
      }
    },

    removeTask(index) {
      this.tasks.splice(index, 1);
    }
  }
};
</script>

<style>
.container {
  width: 400px;
  margin: 50px auto;
  text-align: center;
  font-family: Arial, sans-serif;
}

input {
  padding: 8px;
  width: 220px;
}

button {
  margin-left: 10px;
  padding: 8px 12px;
  cursor: pointer;
}

ul {
  margin-top: 20px;
  padding: 0;
}

li {
  list-style: none;
  margin: 10px 0;
}

li button {
  margin-left: 15px;
  background: crimson;
  color: white;
  border: none;
  padding: 5px 10px;
}
</style>
