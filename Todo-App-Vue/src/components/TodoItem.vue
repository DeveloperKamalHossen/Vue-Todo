<script setup>
import Tasks from '../data/task';
import { ref } from 'vue';

const vueTasks = ref(Tasks);
const newTask = ref('');

// console.log(vueTasks.value);





function add() {
 const taskName = newTask.value && newTask.value .trim();
vueTasks.value.push({
  id: Date.now(),
  text: taskName,
  done: false

})
  
newTask.value = '';

}


function done(task) {
  task.done = !task.done;
}

function remove(task) {
  vueTasks.value = vueTasks.value.filter(t => t.id !== task.id);
}

</script>

<template>

<div>
  
 <h1>Todo List</h1>
 <hr />

<form @submit.prevent="add">

<input class="addTask" v-model="newTask" type="text" placeholder="Add Task" />
<button class="btn">Add</button>

</form>

<!-- Show All Tasks -->
 <ul v-if="vueTasks.length > 0">
    <li v-for="task in vueTasks" :key="task.id">
    <input type="checkbox" :checked="task.done" > {{ task.text }} <strong>{{ task.day }}</strong>

    <button type="button" @click="done(task)">Done</button>
    <button type="button" @click="remove(task)">Remove</button>

    </li>
 </ul>
</div>


</template>

<style scoped>

div {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  /* border: 1px solid #ccc; */
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

h1 {
   text-align: center;
  margin-bottom: 20px;
  color: cadetblue;
  font-weight: bold;
  
}

hr {
  margin-bottom: 40px;
  color: rgb(255, 0, 21);
}

ul {
  list-style-type: none;
  padding: 20px;
}

li {
  display: flex;
  /* justify-content: space-between; লেফট - রাইট এ পাঠাবে */
  justify-content: space-between;
  align-items: center;
  padding: 8px 0;
}

li button {
  margin-left: 10px;
  background-color: cadetblue;
  color: white;
  border: 1px solid cadetblue;
  border-radius: 5px;
  padding: 4px 6px;
  cursor: pointer;
}

li button:hover {
  background-color: transparent;
  color: cadetblue;
}

.addTask {
  width: 80%;
  padding: 8px;
  margin-right: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.btn {
    padding: 8px 30px;
    cursor: pointer;
    background-color: cadetblue;
    color: white;
    border-radius: 5px;
    border: none;
}
.btn:hover {
    background-color: transparent;
    border: cadetblue 1px solid;
    color: cadetblue;
}

</style>