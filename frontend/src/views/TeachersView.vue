<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { api } from '../services/api'

interface Teacher {
  id: number
  firstName: string
  lastName: string
  email: string
  hireDate: string
}

const teachers = ref<Teacher[]>([])
const loading = ref(true)

const headers = [
  { title: 'ID', key: 'id', align: 'start' as const },
  { title: 'First Name', key: 'firstName' },
  { title: 'Last Name', key: 'lastName' },
  { title: 'Email', key: 'email' },
  { title: 'Hire Date', key: 'hireDate' },
  { title: 'Actions', key: 'actions', sortable: false, align: 'end' as const },
]

const loadTeachers = async () => {
  loading.value = true
  try {
    teachers.value = await api.get('/teachers')
  } catch (error) {
    console.error('Failed to load teachers', error)
  } finally {
    loading.value = false
  }
}

const deleteTeacher = async (id: number) => {
  if (!confirm('Are you sure you want to delete this teacher?')) return
  try {
    await api.delete(`/teachers/${id}`)
    await loadTeachers()
  } catch (error) {
    console.error('Failed to delete teacher', error)
  }
}

onMounted(() => {
  loadTeachers()
})
</script>

<template>
  <div>
    <div class="d-flex justify-space-between align-center mb-6">
      <h2 class="text-h4 font-weight-bold text-primary">Teachers</h2>
      <v-btn color="primary" prepend-icon="mdi-plus" elevation="2">Add Teacher</v-btn>
    </div>
    
    <v-card elevation="2" class="rounded-xl">
      <v-data-table
        :headers="headers"
        :items="teachers"
        :loading="loading"
        hover
      >
        <template v-slot:item.hireDate="{ item }">
          {{ new Date(item.hireDate).toLocaleDateString() }}
        </template>
        
        <template v-slot:item.actions="{ item }">
          <v-btn
            icon="mdi-delete"
            variant="text"
            color="error"
            size="small"
            @click="deleteTeacher(item.id)"
          ></v-btn>
        </template>
      </v-data-table>
    </v-card>
  </div>
</template>
