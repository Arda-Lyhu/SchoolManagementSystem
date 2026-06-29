<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { api } from '../services/api'

const totalStudents = ref(0)
const totalTeachers = ref(0)
const totalCourses = ref(0)

onMounted(async () => {
  try {
    const [students, teachers, courses] = await Promise.all([
      api.get('/students'),
      api.get('/teachers'),
      api.get('/courses')
    ])
    totalStudents.value = students.length
    totalTeachers.value = teachers.length
    totalCourses.value = courses.length
  } catch (error) {
    console.error('Failed to load dashboard data', error)
  }
})
</script>

<template>
  <div>
    <h2 class="text-h4 font-weight-bold mb-6 text-primary">Dashboard</h2>
    
    <v-row>
      <v-col cols="12" sm="4">
        <v-card color="surface" elevation="2" class="pa-4 rounded-xl transition-swing hover-raise">
          <v-card-item>
            <template v-slot:prepend>
              <v-icon color="primary" size="x-large" class="mr-4">mdi-account-group</v-icon>
            </template>
            <v-card-title class="text-subtitle-1 text-medium-emphasis text-uppercase">Total Students</v-card-title>
            <div class="text-h3 font-weight-bold mt-2">{{ totalStudents }}</div>
          </v-card-item>
        </v-card>
      </v-col>
      
      <v-col cols="12" sm="4">
        <v-card color="surface" elevation="2" class="pa-4 rounded-xl transition-swing hover-raise">
          <v-card-item>
            <template v-slot:prepend>
              <v-icon color="secondary" size="x-large" class="mr-4">mdi-human-male-board</v-icon>
            </template>
            <v-card-title class="text-subtitle-1 text-medium-emphasis text-uppercase">Total Teachers</v-card-title>
            <div class="text-h3 font-weight-bold mt-2">{{ totalTeachers }}</div>
          </v-card-item>
        </v-card>
      </v-col>
      
      <v-col cols="12" sm="4">
        <v-card color="surface" elevation="2" class="pa-4 rounded-xl transition-swing hover-raise">
          <v-card-item>
            <template v-slot:prepend>
              <v-icon color="info" size="x-large" class="mr-4">mdi-book-open-page-variant</v-icon>
            </template>
            <v-card-title class="text-subtitle-1 text-medium-emphasis text-uppercase">Total Courses</v-card-title>
            <div class="text-h3 font-weight-bold mt-2">{{ totalCourses }}</div>
          </v-card-item>
        </v-card>
      </v-col>
    </v-row>
  </div>
</template>

<style scoped>
.hover-raise:hover {
  transform: translateY(-5px);
}
</style>
