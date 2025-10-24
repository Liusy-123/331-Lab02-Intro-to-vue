<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { RouterLink } from 'vue-router'
import { type Event } from '@/types'
import EventService from '@/services/EventService'

const props = defineProps({
  id: {
    type: String,
    required: true
  }
})

const event = ref<Event | null>(null)
const loading = ref(false)
const error = ref<string | null>(null)

onMounted(() => {
  loading.value = true
  EventService.getEvent(parseInt(props.id))
    .then((response) => {
      event.value = response.data
      error.value = null
    })
    .catch((err) => {
      error.value = 'Failed to load event details'
      console.error('There was an error!', err)
    })
    .finally(() => {
      loading.value = false
    })
})
</script>
<template>
  <div>
    <h1>Event ID: {{ id }}</h1>
    <nav>
      <router-link :to="{ name: 'event-detail-view', params: { id } }">Details</router-link>
      |
      <router-link :to="{ name: 'event-register-view', params: { id } }">Register</router-link>
      |
      <router-link :to="{ name: 'event-edit-view', params: { id } }">Edit</router-link>
    </nav>
    <div v-if="loading">Loading...</div>
    <div v-else-if="error">{{ error }}</div>
    <div v-else-if="event">
      <p>{{ event.time }} on {{ event.date }} @ {{ event.location }}</p>
      <p>{{ event.description }}</p>
    </div>
  </div>
</template>