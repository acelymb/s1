<template>
  <div>
    <h1>Список дел</h1>
    <TaskItem 
      v-for="task in tasks" 
      :key="task.id" 
      :task="task" />
  </div>
</template>

<script setup>
import TaskItem from './components/TaskItem.vue'

const tasks = [
  { id: 1, title: 'оживить vue', text: 'с помощью высших сил и гайдов с гитхаба разобраться+тех документация' },
  { id: 2, title: 'выучить Vue', text: 'изучит тех.доки' },
  { id: 3, title: 'сделать этот проект и закинуть его на гитхабйоу', text: 'сделать задание и закинуть на гитхабчик' }
]
</script>
