<template>
  <div class="h-screen w-full flex bg-[#050c31]">
    <div class="h-screen w-[70%] border-r border-gray-600 p-2">
      <h1 class="text-center text-2xl font-bold mt-5 text-white">Task Manager</h1>

      <div class="flex justify-center ">
        <div class="flex flex-col bg-white rounded p-1">
          <input type="text" class=" bg-white w-90 h-7 font-bold p-3 outline-none" placeholder="Task Title"
            v-model="title">
          <textarea rows="3" cols="50" placeholder="Task content" class="p-3 outline-none text-sm"
            v-model="content"></textarea>
        </div>
        <div class="flex flex-col">
          <button class=" mx-1 mb-1 bg-[#f4c442] text-white w-25 h-20 rounded " @click="addTask">Add Task</button>
          <button class=" mx-1 bg-[#467ffa] text-white w-25 h-10 rounded" @click="clearTask">Clear Task</button>
        </div> 
      </div>

      <!-- <div class="h-px bg-gray-500 my-4"></div> -->
      <h1 class="text-center text-white mt-10 font-bold">All Tasks here</h1>
      <p v-if="tasks.length === 0" class="text-white text-center mt-15 font-bold">No tasks</p>

      <div class="flex flex-wrap gap-1">
        <div class="border bg-white w-50 h-38 rounded p-2" v-for="task in tasks" :key="task.id">
          <h1 class="font-bold">{{ task.title.slice(0, 20) }}...</h1>
          <h2 class="text-xs mb-5">{{ task.content.slice(0, 20) }} ...</h2>

          <div class="bg-gray-300 items-center flex  rounded p-1 gap-1 mb-1 cursor-pointer" v-if="task.completed"><i
              class="bi bi-check-circle-fill text-green-500 "></i>
            <p class="text-xs">completed</p>
          </div>
          <div class="bg-gray-300 items-center flex  rounded p-1 gap-1 mb-1 cursor-pointer" v-else
            @click="task.completed = true">
            <i class="bi bi-circle text-gray-400"></i>
            <p class="text-xs">Pending</p>
          </div>


          <div class=" flex items-center rounded p-1 gap-1 cursor-pointer bg-gray-300" @click="deleteTask(task.id)">
            <i class="bi bi-trash-fill"></i>
            <p class="text-xs">Delete</p>
          </div>
        </div>


      </div>

    </div>

    <div class="h-screen w-[30%] border ">
      <div class="border border-white m-4 p-2 rounded mt-10">
        <h1 class="text-white text-center font-bold">All Active Tasks</h1>
        <h1 class="text-white text-center text-3xl font-bold">{{tasks.length}}</h1>
        <div class="flex justify-evenly mt-2">
          <h1 class="text-white">Pending : {{tasks.length - completedCount}}</h1>
          <h1 class="text-white">Completed : {{completedCount}}</h1>
        </div>
      </div>
    </div>
  </div>
</template>


<script setup lang="ts">
import { ref ,computed } from 'vue';

type Task = {
  id: number
  title: string
  content: string
  completed: boolean
}
const tasks = ref<any[]>([])
const title = ref('')
const content = ref('')

const addTask = () => {
  if (title.value === "" || content.value === "") {
    alert("Fill all fields")
    return
  }
  tasks.value.push({
    id: Date.now(),
    title: title.value,
    content: content.value,
    completed: false
  })
  title.value = ""
  content.value = ""
}

const clearTask = () => {
  title.value = ""
  content.value = ""
}

const deleteTask = (id: number) => {
  tasks.value = tasks.value.filter(task => task.id !== id)
}
const completedCount = computed(() =>
  tasks.value.filter(task => task.completed).length
)

</script>
