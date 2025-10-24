<script setup lang="ts">
import EventCard from '@/components/EventCard.vue'
import { type Event } from '@/types'
import { ref, computed, watchEffect } from 'vue'
import { RouterLink, useRouter } from 'vue-router'
import EventService from '@/services/EventService'

const events = ref<Event[] | null>(null)
const totalEvents = ref(0)
const router = useRouter()

const changePageSize = (event: Event) => {
  const target = event.target as HTMLSelectElement
  const newPageSize = parseInt(target.value)
  // 当页面大小改变时，重置到第一页
  router.push({
    name: 'event-list-view',
    query: { page: '1', pageSize: newPageSize.toString() }
  })
}
const props = defineProps({
  page: {
    type: Number,
    required: true
  },
  pageSize: {
    type: Number,
    required: true
  }
})
const page = computed(() => props.page)
const pageSizeValue = computed(() => props.pageSize)
const hasNexPage = computed(() => {
  const totalPages = Math.ceil(totalEvents.value / pageSizeValue.value)
  return page.value < totalPages
})

watchEffect(() => {
  events.value = null
  EventService.getEvents(pageSizeValue.value, page.value)
    .then((response) => {
      totalEvents.value = parseInt(response.headers['x-total-count'] || '0')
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
            description: 'A festival celebrating local artists and their work.',
            category: 'Arts',
            organizer: 'Community Arts Council',
            petsAllowed: false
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
          description: 'A festival celebrating local artists and their work.',
          category: 'Arts',
          organizer: 'Community Arts Council',
          petsAllowed: false
        }
      ]
    })
})
</script>

<template>
  <div class="event-list-view">
    <h1>Upcoming Events</h1>
    <div class="page-size-selector">
      <span>Events per page:</span>
      <select :value="pageSizeValue" @change="changePageSize">
        <option value="1">1</option>
        <option value="2">2</option>
        <option value="3">3</option>
        <option value="5">5</option>
      </select>
    </div>
    <div class="events">
      <EventCard v-for="event in events" :key="event.id" :event="event" />
      <div class="pagination">
        <RouterLink
          id="page-prev"
          :to="{ name: 'event-list-view', query: { page: page - 1, pageSize: pageSizeValue } }"
          rel="prev"
          v-if="page != 1"
          >&#60; Prev Page</RouterLink
        >

        <RouterLink
          id="page-next"
          :to="{ name: 'event-list-view', query: { page: page + 1, pageSize: pageSizeValue } }"
          rel="next"
          v-if="hasNexPage"
          >Next Page &#62;</RouterLink
        >
      </div>
    </div>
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

.pagination {
  display: flex;
  width: 290px;
  margin-top: 20px;
}

.pagination a {
  flex: 1;
  text-decoration: none;
  color: #2c3e50;
}

#page-prev {
  text-align: left;
}

#page-next {
  text-align: right;
}

.page-size-selector {
  margin: 20px 0;
  display: flex;
  align-items: center;
  gap: 10px;
}

.page-size-selector select {
  padding: 5px;
  border-radius: 4px;
  border: 1px solid #ccc;
}
</style>