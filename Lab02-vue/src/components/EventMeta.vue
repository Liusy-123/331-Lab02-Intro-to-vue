<script setup lang="ts">
import type { Event } from '@/types'

interface Props {
  event: Event
}

defineProps<Props>()
</script>

<template>
  <div class="event-meta">
    <p>Category: {{ event.category }}</p>
    <p>Organizer: {{ event.organizer }}</p>
  </div>
</template>

<style scoped>
.event-meta {
  text-align: right;
}

.event-meta p {
  font-size: 14px; /* 设置相同的字体大小 */
  margin: 4px 0;
}
</style>