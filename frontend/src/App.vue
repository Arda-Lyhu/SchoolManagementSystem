<script setup lang="ts">
import { ref } from 'vue'
import { RouterView } from 'vue-router'

const drawer = ref(true)
const items = [
  { title: 'Dashboard', icon: 'mdi-view-dashboard', to: '/' },
  { title: 'Students', icon: 'mdi-account-group', to: '/students' },
  { title: 'Teachers', icon: 'mdi-human-male-board', to: '/teachers' },
  { title: 'Courses', icon: 'mdi-book-open-page-variant', to: '/courses' },
]
</script>

<template>
  <v-app>
    <v-navigation-drawer v-model="drawer" app color="surface">
      <v-list-item title="School MS" subtitle="Management System" class="py-4">
        <template v-slot:prepend>
          <v-icon color="primary" size="large">mdi-school</v-icon>
        </template>
      </v-list-item>
      
      <v-divider></v-divider>

      <v-list density="compact" nav>
        <v-list-item v-for="item in items" :key="item.title" :to="item.to" :prepend-icon="item.icon" :title="item.title" color="primary"></v-list-item>
      </v-list>
    </v-navigation-drawer>

    <v-app-bar app color="background" elevation="1">
      <v-app-bar-nav-icon @click="drawer = !drawer"></v-app-bar-nav-icon>
      <v-toolbar-title>Admin Portal</v-toolbar-title>
    </v-app-bar>

    <v-main>
      <v-container fluid>
        <RouterView />
      </v-container>
    </v-main>
  </v-app>
</template>

<style>
/* Any global overrides can go here */
</style>
