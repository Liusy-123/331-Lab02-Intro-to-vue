<script setup lang="ts">
import { toRefs } from 'vue'
import { type Event } from '@/types'

const props = defineProps<{
  event: Event
  id: string
}>()
// eslint-disable-next-line @typescript-eslint/no-unused-vars
const { event } = toRefs(props)
</script>
<template>
  <div v-if="event">
    <h2>Edit Event: {{ event.title }}</h2>
    <p>Edit event here</p>
    <form>
      <div>
        <label for="title">Title:</label>
        <input type="text" id="title" :value="event.title" />
      </div>
      <div>
        <label for="date">Date:</label>
        <input type="date" id="date" :value="event.date" />
      </div>
      <div>
        <label for="time">Time:</label>
        <input type="time" id="time" :value="event.time" />
      </div>
      <div>
        <label for="location">Location:</label>
        <input type="text" id="location" :value="event.location" />
      </div>
      <div>
        <label for="description">Description:</label>
        <textarea id="description" :value="event.description"></textarea>
      </div>
      <button type="submit">Save Changes</button>
    </form>
  </div>
</template>