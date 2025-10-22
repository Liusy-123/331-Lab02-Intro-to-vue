<script setup lang="ts">
import type { Student } from '@/types/student'

const props = defineProps<{
  student: Student
}>()
</script>

<template>
  <div class="student-card">
    <h3>{{ student.name }} {{ student.surname }}</h3>
    <p class="gpa">GPA: {{ student.gpa }}</p>
  </div>
</template>

<style scoped>
.student-card {
  background-color: #f8f9fa;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  text-align: center;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.student-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
}

.student-card h3 {
  margin: 0 0 10px 0;
  color: #333;
  font-size: 1.2rem;
}

.gpa {
  margin: 0;
  color: #666;
  font-size: 1.1rem;
  font-weight: 500;
}
</style>