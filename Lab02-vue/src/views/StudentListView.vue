<script setup lang="ts">
import StudentCard from '@/components/StudentCard.vue'
import type { Student } from '@/types/student'
import { ref, onMounted } from 'vue'
import StudentService from '@/services/StudentService'

const students = ref<Student[]>(null)
const error = ref<string>(null)

onMounted(() => {
  StudentService.getStudents()
    .then((response) => {
      // 添加数据验证，确保返回的是数组
      if (Array.isArray(response.data)) {
        students.value = response.data.map(student => ({
          id: student.id || 0,
          name: student.name || 'Unknown',
          surname: student.surname || 'Unknown',
          gpa: student.gpa || 0
        }))
      } else {
        console.error('Invalid data format:', response.data)
        error.value = 'Received invalid data format'
      }
    })
    .catch((err) => {
      console.error('There was an error fetching students:', err)
      error.value = 'Failed to load student data. API may be unavailable.'
      // 为演示目的提供模拟数据
      students.value = [
        { id: 1, name: 'John', surname: 'Doe', gpa: 3.8 },
        { id: 2, name: 'Jane', surname: 'Smith', gpa: 4.0 },
        { id: 3, name: 'Mike', surname: 'Johnson', gpa: 3.5 }
      ]
    })
})
</script>

<template>
  <div class="students-view">
    <h1>Student Information</h1>
    
    <div v-if="error" class="error-message">
      {{ error }}
    </div>
    
    <div v-else-if="students" class="students-container">
      <StudentCard 
        v-for="student in students" 
        :key="student.id" 
        :student="student" 
      />
    </div>
    
    <div v-else class="loading">
      Loading students...
    </div>
  </div>
</template>

<style scoped>
.students-view {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.students-view h1 {
  text-align: center;
  margin-bottom: 30px;
  color: #333;
}

.students-container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 20px;
  justify-items: center;
}

.loading {
  text-align: center;
  padding: 40px;
  color: #666;
  font-size: 1.1rem;
}

.error-message {
  text-align: center;
  padding: 20px;
  background-color: #fee;
  color: #c33;
  border-radius: 8px;
  margin-bottom: 20px;
}

@media (max-width: 600px) {
  .students-container {
    grid-template-columns: 1fr;
  }
}
</style>