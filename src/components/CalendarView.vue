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
  dateClick,
  datesSet: updateTitle,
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

const isPopupOpen = ref(false)
const events = ref([])
const popupPosition = ref({
  x: 0,
  y: 0,
})

const newEvent = ref({
  title: '',
  date: '',
  time: '12:00',
})

function dateClick(info: any) {
  const rect = info.jsEvent.target.getBoundingClientRect()

  popupPosition.value = {
    x: rect.left + rect.width / 2,
    y: rect.top + rect.height,
  }

  newEvent.value.date = info.dateStr
  isPopupOpen.value = true
}

function saveEvent() {
  if (!newEvent.value.title) return

  const start = new Date(`${newEvent.value.date}T${newEvent.value.time}`)

  const event = {
    id: Date.now().toString(),
    title: newEvent.value.title.slice(0, 30),
    start,
    allDay: false,
    color: '#3B86FF',
  }

  events.value.push(event)
  calendarRef.value?.getApi().addEvent(event)

  isPopupOpen.value = false

  newEvent.value = {
    title: '',
    date: '',
    time: '12:00',
  }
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
      <FullCalendar ref="calendarRef" :options="calendarOptions" :events="events" />
    </div>
  </div>
  <div
    v-if="isPopupOpen"
    class="popup"
    :style="{
      top: popupPosition.y + 'px',
      left: popupPosition.x + 'px',
    }">
    <div class="popup-arrow"></div>
    <button class="popup-close" @click="isPopupOpen = false">×</button>
    <input v-model="newEvent.title" placeholder="event name" />
    <input type="date" v-model="newEvent.date" />
    <input type="time" v-model="newEvent.time" />
    <div class="popup-actions">
      <button class="cancel" @click="isPopupOpen = false">Cancel</button>
      <button class="save" @click="saveEvent">Save</button>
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

.popup {
  position: fixed;
  transform: translateX(-50%);

  width: 260px;
  background: #fff;
  border-radius: 10px;
  padding: 16px;

  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  z-index: 1000;

  display: flex;
  flex-direction: column;
  gap: 12px;
}

.popup input {
  border: none;
  border-bottom: 1px solid #ddd;
  padding: 6px;
  outline: none;
}

.popup-actions {
  display: flex;
  justify-content: space-between;
}

.popup-arrow {
  position: absolute;
  top: -8px;
  left: 50%;
  transform: translateX(-50%);

  width: 0;
  height: 0;

  border-left: 8px solid transparent;
  border-right: 8px solid transparent;
  border-bottom: 8px solid white;
}

.popup-close {
  position: absolute;
  top: 8px;
  right: 8px;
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
