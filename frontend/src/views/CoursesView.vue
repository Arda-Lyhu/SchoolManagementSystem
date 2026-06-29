<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { api } from '../services/api'

interface Course {
  id: number
  title: string
  credits: number
  teacherId?: number
  teacher?: {
    firstName: string
    lastName: string
  }
}

const courses = ref<Course[]>([])
const loading = ref(true)

const headers = [
  { title: 'ID', key: 'id', align: 'start' as const },
  { title: 'Title', key: 'title' },
  { title: 'Credits', key: 'credits' },
  { title: 'Teacher', key: 'teacher' },
  { title: 'Actions', key: 'actions', sortable: false, align: 'end' as const },
]

const loadCourses = async () => {
  loading.value = true
  try {
    courses.value = await api.get('/courses')
  } catch (error) {
    console.error('Failed to load courses', error)
  } finally {
    loading.value = false
  }
}

const deleteCourse = async (id: number) => {
  if (!confirm('Are you sure you want to delete this course?')) return
  try {
    await api.delete(`/courses/${id}`)
    await loadCourses()
  } catch (error) {
    console.error('Failed to delete course', error)
  }
}

onMounted(() => {
  loadCourses()
})
</script>

<template>
  <div>
    <div class="d-flex justify-space-between align-center mb-6">
      <h2 class="text-h4 font-weight-bold text-primary">Courses</h2>
      <v-btn color="primary" prepend-icon="mdi-plus" elevation="2">Add Course</v-btn>
    </div>
    
    <v-card elevation="2" class="rounded-xl">
      <v-data-table
        :headers="headers"
        :items="courses"
        :loading="loading"
        hover
      >
        <template v-slot:item.teacher="{ item }">
          {{ item.teacher ? `${item.teacher.firstName} ${item.teacher.lastName}` : 'Unassigned' }}
        </template>
        
        <template v-slot:item.actions="{ item }">
          <v-btn
            icon="mdi-delete"
            variant="text"
            color="error"
            size="small"
            @click="deleteCourse(item.id)"
          ></v-btn>
        </template>
      </v-data-table>
    </v-card>
  </div>
</template>
