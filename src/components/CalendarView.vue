<script setup lang="ts">
import { ref } from 'vue'

import FullCalendar from '@fullcalendar/vue3'
import dayGridPlugin from '@fullcalendar/daygrid'
import timeGridPlugin from '@fullcalendar/timegrid'
import interactionPlugin from '@fullcalendar/interaction'

const calendarRef = ref<any>(null)
const currentTitle = ref<string>('')

const calendarOptions = {
  plugins: [dayGridPlugin, timeGridPlugin, interactionPlugin],
  initialView: 'dayGridMonth',
  headerToolbar: false,
  editable: true,
  selectable: true,
  fixedWeekCount: false,

  // events: [
  //   { title: 'Event 1', date: '2026-04-10' },
  //   { title: 'Event 2', date: '2026-04-12' },
  // ],
}

function getApi() {
  return calendarRef.value.getApi()
}

function today() {
  getApi().today()
}

function prev() {
  getApi().prev()
}

function next() {
  getApi().next()
}

function changeView(view: string) {
  getApi().changeView(view)
}

function updateTitle() {
  currentTitle.value = getApi().view.title
}
</script>

<template>
  <div class="calendar">
    <h1 class="calendar-title">Calendar</h1>
    <div class="calendar-card">
      <div class="calendar-header">
        <div class="calendar-header__top">
          <div class="calendar-header__title">Calendar View</div>
          <div class="calendar-header__actions">
            <button @click="changeView('dayGridMonth')">Month</button>
            <button @click="changeView('timeGridWeek')">Week</button>
            <button @click="changeView('timeGridDay')">Day</button>
            <button>Agenda</button>
          </div>
        </div>
        <div class="calendar-header__bottom">
          <div class="calendar-header__buttons">
            <div class="calendar-header__actions">
              <button class="button-today" @click="today">Today</button>
              <button @click="prev">Back</button>
              <button @click="next">Next</button>
            </div>
          </div>
          <h2 class="calendar-header__month">{{ currentTitle }}</h2>
          <div class="calendar-header__blank"></div>
        </div>
      </div>
      <FullCalendar
        ref="calendarRef"
        :options="{
          ...calendarOptions,
          datesSet: updateTitle,
        }" />
    </div>
  </div>
</template>

<style lang="scss">
.calendar-title {
  font-size: 28px;
  color: #43425d;
  margin-bottom: 30px;
}

.calendar-card {
  background-color: #fff;
  padding: 20px;
  box-shadow: 0px 2px 6px #0000000a;
}

.calendar-header__actions {
  box-shadow: 0px 2px 3px #0000000d;
  border: 1px solid #d7dae2;
  border-radius: 4px;
  opacity: 1;
  width: fit-content;

  & > button {
    padding: 8px 16px;
    color: #4d4f5c;
    font-weight: 600;

    &:not(:last-child) {
      border-right: 1px solid #d7dae2;
    }

    &:hover {
      color: #3b86ff;
    }

    &:focus {
      color: #3b86ff;
    }
  }
}

.calendar-header__top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;
}

.calendar-header__title {
  font-size: 18px;
}

.calendar-header__bottom {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;

  .calendar-header__buttons {
    flex: 1;
  }

  .calendar-header__month {
    flex: 1;
    text-align: center;
  }

  .calendar-header__blank {
    flex: 1;
  }
}

.fc-col-header-cell .fc-scrollgrid-sync-inner {
  background-color: #f5f6fa;
}

.fc-col-header-cell .fc-scrollgrid-sync-inner a {
  color: #a3a6b4;
  text-transform: uppercase;
  padding: 16px;
  font-size: 11px;
}

.fc-theme-standard .fc-scrollgrid {
  border: none;
  border-left: 2px solid #f5f6fa;
  border-top: 2px solid #f5f6fa;
}

.fc-theme-standard td,
.fc-theme-standard th {
  border: 2px solid #eaf0f4;
}

.fc-col-header-cell .fc-theme-standard td,
.fc-col-header-cell .fc-theme-standard th {
  border-color: #f5f6fa !important;
}

.fc .fc-daygrid-day.fc-day-today {
  background-color: #f5f6fa;
}

.fc-daygrid-day-number {
  color: #43425d;
  font-size: 15px;
}

.fc-timegrid-col.fc-day-today {
  background-color: #f5f6fa !important;
}
</style>
