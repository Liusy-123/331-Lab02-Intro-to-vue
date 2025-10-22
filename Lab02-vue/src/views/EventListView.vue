<script setup lang="ts">
import EventCard from '@/components/EventCard.vue'
import type { Event } from '@/types'
import { ref, onMounted } from 'vue'
import EventService from '@/services/EventService'

const events = ref<Event[]>(null)

onMounted(() => {
  EventService.getEvents()
    .then((response) => {
      // 检查响应数据的格式
      if (Array.isArray(response.data)) {
        // 如果是直接的事件数组
        events.value = response.data
      } else if (response.data && Array.isArray(response.data.events)) {
        // 如果事件数组嵌套在events属性中
        events.value = response.data.events
      } else {
        console.error('Unexpected data format:', response.data)
        // 提供模拟数据作为后备
        events.value = [
          {
            id: 1,
            title: 'Community Art Festival',
            date: '2023-10-15',
            time: '10:00',
            location: 'City Park',
            description: 'A festival celebrating local artists and their work.'
          }
        ]
      }
    })
    .catch((error) => {
      console.error('There was an error fetching events:', error)
      // 出错时提供模拟数据
      events.value = [
        {
          id: 1,
          title: 'Community Art Festival',
          date: '2023-10-15',
          time: '10:00',
          location: 'City Park',
          description: 'A festival celebrating local artists and their work.'
        }
      ]
    })
})
</script>

<template>
  <h1>Events For Good</h1>
  <div class="events">
    <div v-if="events" v-for="event in events" :key="event.id" class="event-container">
      <EventCard :event="event" />
    </div>
    <div v-else>Loading events...</div>
  </div>
</template>

<style scoped>
.events {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
}

.event-container {
  width: 100%;
  max-width: 600px;
}
</style>