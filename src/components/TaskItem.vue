<template>
  <div class="task-card">
    <h2>{{ task.title }}</h2>
    <p>{{ task.text }}</p>
  </div>
</template>

<script setup>
defineProps({
  task: Object
})
</script>

<style scoped>
.task-card {
  border: 1px solid #ddd;
  padding: 10px;
  margin-bottom: 10px;
  border-radius: 5px;
}
</style>
