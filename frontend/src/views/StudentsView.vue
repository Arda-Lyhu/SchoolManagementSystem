<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { api } from '../services/api'

interface Student {
  id: number
  firstName: string
  lastName: string
  email: string
  enrollmentDate: string
}

const students = ref<Student[]>([])
const loading = ref(true)

const headers = [
  { title: 'ID', key: 'id', align: 'start' as const },
  { title: 'First Name', key: 'firstName' },
  { title: 'Last Name', key: 'lastName' },
  { title: 'Email', key: 'email' },
  { title: 'Enrollment Date', key: 'enrollmentDate' },
  { title: 'Actions', key: 'actions', sortable: false, align: 'end' as const },
]

const loadStudents = async () => {
  loading.value = true
  try {
    students.value = await api.get('/students')
  } catch (error) {
    console.error('Failed to load students', error)
  } finally {
    loading.value = false
  }
}

const deleteStudent = async (id: number) => {
  if (!confirm('Are you sure you want to delete this student?')) return
  try {
    await api.delete(`/students/${id}`)
    await loadStudents()
  } catch (error) {
    console.error('Failed to delete student', error)
  }
}

onMounted(() => {
  loadStudents()
})
</script>

<template>
  <div>
    <div class="d-flex justify-space-between align-center mb-6">
      <h2 class="text-h4 font-weight-bold text-primary">Students</h2>
      <v-btn color="primary" prepend-icon="mdi-plus" elevation="2">Add Student</v-btn>
    </div>
    
    <v-card elevation="2" class="rounded-xl">
      <v-data-table
        :headers="headers"
        :items="students"
        :loading="loading"
        hover
      >
        <template v-slot:item.enrollmentDate="{ item }">
          {{ new Date(item.enrollmentDate).toLocaleDateString() }}
        </template>
        
        <template v-slot:item.actions="{ item }">
          <v-btn
            icon="mdi-delete"
            variant="text"
            color="error"
            size="small"
            @click="deleteStudent(item.id)"
          ></v-btn>
        </template>
      </v-data-table>
    </v-card>
  </div>
</template>
