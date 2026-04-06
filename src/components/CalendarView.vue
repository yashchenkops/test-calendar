<script setup lang="ts">
import FullCalendar from '@fullcalendar/vue3'
import dayGridPlugin from '@fullcalendar/daygrid'
import timeGridPlugin from '@fullcalendar/timegrid'
import interactionPlugin from '@fullcalendar/interaction'

const calendarOptions = {
  plugins: [dayGridPlugin, timeGridPlugin, interactionPlugin],
  initialView: 'dayGridMonth',
  headerToolbar: {
    left: 'today,prev,next',
    center: 'title',
    right: 'dayGridMonth,timeGridWeek,timeGridDay',
  },
  editable: true,
  selectable: true,

  events: [
    { title: 'Event 1', date: '2026-04-10' },
    { title: 'Event 2', date: '2026-04-12' },
  ],
}
</script>

<template>
  <div>
    <h1 class="title">Calendar</h1>
    <div class="calendar-card">
      <h3>Calendar View</h3>
      <FullCalendar :options="calendarOptions" />
    </div>
  </div>
</template>

<style scoped>
.calendar-card {
  background-color: #fff;
  padding: 20px;
  box-shadow: 0px 2px 6px #0000000A;
}
</style>
