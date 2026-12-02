<template>
  <div class="schedule">
    <!-- หัวปฏิทิน: เลื่อนเดือน -->
    <div class="sc-head">
      <Button icon="pi pi-chevron-left" text rounded size="small" aria-label="เดือนก่อนหน้า" @click="shiftMonth(-1)" />
      <div class="sc-title" aria-live="polite">{{ monthTitle }}</div>
      <Button icon="pi pi-chevron-right" text rounded size="small" aria-label="เดือนถัดไป" @click="shiftMonth(1)" />
      <Button v-if="!isCurrentMonth" label="วันนี้" text size="small" @click="goToday" />
      <div class="sc-view" role="group" aria-label="รูปแบบการแสดง">
        <button type="button" :class="{ active: view === 'grid' }" :aria-pressed="view === 'grid'" @click="setView('grid')">
          <i class="pi pi-calendar"></i> ปฏิทิน
        </button>
        <button type="button" :class="{ active: view === 'list' }" :aria-pressed="view === 'list'" @click="setView('list')">
          <i class="pi pi-list"></i> รายการ
        </button>
      </div>
    </div>

    <!-- สรุปเดือนนี้ -->
    <div class="sc-summary">
      <span><b>{{ summary.workDays }}</b> วันที่ลงงาน</span>
      <span v-if="summary.advanceDays" class="sum-advance"><b>{{ summary.advanceDays }}</b> วันลงล่วงหน้า</span>
      <span><b>{{ fmt(summary.leaveDays) }}</b> วันลา</span>
      <span v-if="summary.pendingLeaves" class="sum-pending"><b>{{ summary.pendingLeaves }}</b> ใบรออนุมัติ</span>
    </div>

    <template v-if="view === 'grid'">
    <div class="sc-grid-wrap">
      <div class="sc-grid" role="grid" :aria-label="`ปฏิทินของ ${userLabel} ${monthTitle}`">
        <div v-for="(d, i) in weekDays" :key="'h' + i" class="sc-dow" :class="{ weekend: i >= 5 }" role="columnheader">{{ d }}</div>
        <button
          v-for="day in gridDays"
          :key="day.iso"
          type="button"
          class="sc-day"
          :class="{
            other: !day.inMonth,
            off: day.off,
            today: day.iso === todayIso,
            selected: day.iso === selectedIso,
            'has-leave': day.leaves.length,
            'has-work': day.works.length
          }"
          :aria-label="dayAriaLabel(day)"
          :aria-pressed="day.iso === selectedIso"
          @click="selectedIso = day.iso"
        >
          <span class="sc-num">{{ day.date.getDate() }}</span>
          <span v-if="day.holiday" class="sc-holiday" :title="day.holiday">{{ day.holiday }}</span>
          <span
            v-for="lv in day.leaves.slice(0, 2)"
            :key="'l' + lv.id"
            class="sc-leave"
            :class="{ pending: lv.isPending }"
            :style="leaveStyle(lv)"
          >{{ lv.shortLabel }}</span>
          <!-- งาน: SO + ชื่องาน (ชี้ค้างเห็นเวลา/ขั้นตอน/สถานที่) — ไม่พอที่ให้ขึ้น +N -->
          <span
            v-for="w in day.works.slice(0, workLines(day))"
            :key="'w' + w.id"
            class="sc-work"
            :class="{ advance: day.iso > todayIso }"
            :title="workTitle(w)"
          ><b v-if="w.so_number" class="sc-so">{{ w.so_number }}</b> {{ w.task_name || 'ไม่ระบุโครงการ' }}</span>
          <span v-if="day.works.length > workLines(day)" class="sc-more">+{{ day.works.length - workLines(day) }} งาน</span>
          <!-- จอแคบ: จุดสีแทนข้อความ -->
          <span class="sc-dots" aria-hidden="true">
            <i v-for="lv in day.leaves.slice(0, 2)" :key="'d' + lv.id" class="dot" :class="{ pending: lv.isPending }" :style="{ background: lv.isPending ? 'transparent' : lv.color, borderColor: lv.color }"></i>
            <i v-if="day.works.length" class="dot" :class="day.iso > todayIso ? 'dot-advance' : 'dot-work'"></i>
          </span>
        </button>
      </div>
      <div v-if="loading" class="sc-loading"><i class="pi pi-spin pi-spinner"></i> กำลังโหลด...</div>
    </div>

    <div class="sc-legend" aria-hidden="true">
      <span><i class="lg lg-off"></i>วันหยุด</span>
      <span><i class="lg lg-leave"></i>ลา (อนุมัติแล้ว)</span>
      <span><i class="lg lg-leave-pending"></i>ลา (รออนุมัติ)</span>
      <span><i class="lg lg-work"></i>ลงงานแล้ว</span>
      <span><i class="lg lg-advance"></i>ลงล่วงหน้า</span>
    </div>

    <p v-if="loadError" class="sc-error" role="alert"><i class="pi pi-exclamation-triangle"></i> {{ loadError }}</p>

    <!-- รายละเอียดวันที่เลือก -->
    <div v-if="selectedDay" class="sc-detail">
      <div class="sd-title">
        {{ longDate(selectedDay.date) }}
        <span v-if="selectedDay.holiday" class="sd-tag sd-tag-off">วันหยุด: {{ selectedDay.holiday }}</span>
        <span v-else-if="selectedDay.weekend" class="sd-tag sd-tag-off">เสาร์-อาทิตย์</span>
      </div>

      <div v-if="!selectedDay.leaves.length && !selectedDay.works.length" class="sd-empty">ไม่มีการลาหรือรายการลงงาน</div>

      <div v-for="lv in selectedDay.leaves" :key="'dl' + lv.id" class="sd-item sd-leave" :style="{ borderLeftColor: lv.color }">
        <div class="sd-line">
          <span class="sd-badge" :style="{ backgroundColor: $accessibleBg(lv.color) }">{{ lv.typeLabel }}</span>
          <span class="sd-time"><i class="pi pi-clock"></i> {{ lv.timeText }}</span>
          <span class="sd-status" :class="'st-' + lv.status">{{ lv.statusLabel }}</span>
        </div>
        <div class="sd-sub">ทั้งใบ {{ lv.rangeText }} · {{ fmt(lv.total_days) }} วัน</div>
      </div>

      <div v-for="w in selectedDay.works" :key="'dw' + w.id" class="sd-item sd-work" :class="{ advance: selectedDay.iso > todayIso }">
        <div class="sd-line">
          <span class="sd-time"><i class="pi pi-clock"></i> {{ hhmm(w.start_time) }}–{{ hhmm(w.end_time) }}</span>
          <span v-if="selectedDay.iso > todayIso" class="sd-tag sd-tag-advance">ลงล่วงหน้า</span>
          <span v-if="w.work_status" class="sd-status">{{ statusLabel(w.work_status) }}</span>
        </div>
        <div class="sd-project">{{ w.task_name || 'ไม่ระบุโครงการ' }}<span v-if="w.so_number" class="sd-so"> ({{ w.so_number }})</span></div>
        <div v-if="stepNames(w)" class="sd-sub"><i class="pi pi-list"></i> {{ stepNames(w) }}</div>
        <div v-if="w.location" class="sd-sub"><i class="pi pi-map-marker"></i> {{ w.location }}</div>
        <div v-if="w.work_description" class="sd-desc">{{ w.work_description }}</div>
        <div v-if="loggedEarly(w)" class="sd-sub sd-logged">ลงไว้เมื่อ {{ shortDateTime(w.created_at) }}</div>
      </div>
    </div>
    </template>

    <!-- มุมมองรายการ: ทุกวันในเดือนที่มีงาน/ลา/วันหยุด อ่านง่ายบนมือถือ -->
    <div v-else class="sc-list" :aria-busy="loading">
      <p v-if="loadError" class="sc-error" role="alert"><i class="pi pi-exclamation-triangle"></i> {{ loadError }}</p>
      <div v-if="loading && !agenda.length" class="sd-empty"><i class="pi pi-spin pi-spinner"></i> กำลังโหลด...</div>
      <div v-else-if="!agenda.length" class="sd-empty">เดือนนี้ไม่มีการลา การลงงาน หรือวันหยุด</div>
      <div v-for="day in agenda" :key="'a' + day.iso" class="ag-day" :class="{ today: day.iso === todayIso, off: day.off }">
        <div class="ag-date" :aria-label="longDate(day.date)">
          <span class="ag-dow">{{ dowShort(day.date) }}</span>
          <span class="ag-num">{{ day.date.getDate() }}</span>
        </div>
        <div class="ag-items">
          <div v-if="day.holiday" class="ag-holiday"><i class="pi pi-flag"></i> วันหยุด: {{ day.holiday }}</div>
          <div v-for="lv in day.leaves" :key="'al' + lv.id" class="ag-item" :style="{ borderLeftColor: lv.color }">
            <div class="ag-line">
              <span class="sd-badge" :style="{ backgroundColor: $accessibleBg(lv.color) }">{{ lv.typeLabel }}</span>
              <span class="ag-time">{{ lv.timeText }}</span>
              <span class="sd-status" :class="'st-' + lv.status">{{ lv.statusLabel }}</span>
            </div>
          </div>
          <div v-for="w in day.works" :key="'aw' + w.id" class="ag-item ag-work" :class="{ advance: day.iso > todayIso }">
            <div class="ag-line">
              <span class="ag-time">{{ hhmm(w.start_time) }}–{{ hhmm(w.end_time) }}</span>
              <b v-if="w.so_number" class="ag-so">{{ w.so_number }}</b>
              <span class="ag-task">{{ w.task_name || 'ไม่ระบุโครงการ' }}</span>
              <span v-if="day.iso > todayIso" class="sd-tag sd-tag-advance">ล่วงหน้า</span>
            </div>
            <div v-if="stepNames(w) || w.location" class="ag-sub">{{ [stepNames(w), w.location].filter(Boolean).join(' · ') }}</div>
            <div v-if="w.work_description" class="ag-desc">{{ w.work_description }}</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from '@/utils/axiosConfig'

// ข้อมูลที่ใช้ร่วมทุกคน โหลดครั้งเดียวต่อการเปิดเว็บ
const shared = { holidays: null, leaveTypes: null, statuses: null }
const THAI_MONTHS = ['มกราคม', 'กุมภาพันธ์', 'มีนาคม', 'เมษายน', 'พฤษภาคม', 'มิถุนายน', 'กรกฎาคม', 'สิงหาคม', 'กันยายน', 'ตุลาคม', 'พฤศจิกายน', 'ธันวาคม']
const THAI_MONTHS_SHORT = ['ม.ค.', 'ก.พ.', 'มี.ค.', 'เม.ย.', 'พ.ค.', 'มิ.ย.', 'ก.ค.', 'ส.ค.', 'ก.ย.', 'ต.ค.', 'พ.ย.', 'ธ.ค.']
const THAI_DAYS = ['อาทิตย์', 'จันทร์', 'อังคาร', 'พุธ', 'พฤหัสบดี', 'ศุกร์', 'เสาร์']
const LEAVE_STATUS = { pending: 'รออนุมัติ', pending_level2: 'รออนุมัติขั้น 2', approved: 'อนุมัติแล้ว', cancel: 'ขอยกเลิก' }
const pad = (n) => String(n).padStart(2, '0')
const ymd = (d) => `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}`
// จอแคบ (มือถือ) เริ่มที่มุมมองรายการ — ช่องปฏิทินเล็กเกินจะใส่ชื่องาน / จำที่ผู้ใช้เลือกไว้ในเครื่อง
const VIEW_KEY = 'userScheduleView'
const initialView = () => {
  try {
    const saved = localStorage.getItem(VIEW_KEY)
    if (saved === 'grid' || saved === 'list') return saved
  } catch { /* storage ใช้ไม่ได้ */ }
  return typeof window !== 'undefined' && window.matchMedia && window.matchMedia('(max-width: 560px)').matches ? 'list' : 'grid'
}
const parseYmd = (s) => { const [y, m, d] = String(s).slice(0, 10).split('-').map(Number); return new Date(y, m - 1, d) }

export default {
  name: 'UserScheduleCalendar',
  props: {
    userId: { type: Number, required: true },
    userLabel: { type: String, default: '' }
  },
  data() {
    const now = new Date()
    return {
      month: new Date(now.getFullYear(), now.getMonth(), 1),
      selectedIso: ymd(now),
      todayIso: ymd(now),
      works: [],
      leaves: [],
      holidayMap: {},
      leaveTypeMap: {},
      statusMap: {},
      loading: false,
      loadError: '',
      weekDays: ['จ', 'อ', 'พ', 'พฤ', 'ศ', 'ส', 'อา'],
      view: initialView(),
      requestSeq: 0
    }
  },
  computed: {
    monthTitle() {
      return `${THAI_MONTHS[this.month.getMonth()]} ${this.month.getFullYear() + 543}`
    },
    isCurrentMonth() {
      const now = new Date()
      return this.month.getFullYear() === now.getFullYear() && this.month.getMonth() === now.getMonth()
    },
    // ช่วงที่แสดงบนตาราง (เริ่มวันจันทร์ ครบสัปดาห์)
    range() {
      const first = new Date(this.month)
      const start = new Date(first)
      start.setDate(1 - ((first.getDay() + 6) % 7))
      const last = new Date(first.getFullYear(), first.getMonth() + 1, 0)
      const end = new Date(last)
      end.setDate(last.getDate() + (6 - ((last.getDay() + 6) % 7)))
      return { start, end }
    },
    // ใบลาแยกตามวัน (เฉพาะวันทำงาน — ใบหลายวันที่คร่อมเสาร์-อาทิตย์/วันหยุดไม่ได้ลาวันนั้นจริง)
    leavesByDay() {
      const map = {}
      for (const lv of this.leaves) {
        const s = new Date(lv.start_datetime)
        const e = new Date(lv.end_datetime)
        if (isNaN(s) || isNaN(e)) continue
        const type = this.leaveTypeMap[lv.leave_type] || {}
        const color = type.color || '#6c757d'
        const label = type.label || lv.leave_type
        const sIso = ymd(s)
        const eIso = ymd(e)
        for (let d = parseYmd(sIso); ymd(d) <= eIso; d.setDate(d.getDate() + 1)) {
          const iso = ymd(d)
          if (this.isOff(d)) continue
          const time = sIso === eIso ? `${this.hm(s)}–${this.hm(e)}` : iso === sIso ? `ตั้งแต่ ${this.hm(s)}` : iso === eIso ? `ถึง ${this.hm(e)}` : 'ทั้งวัน'
          if (!map[iso]) map[iso] = []
          map[iso].push({
            ...lv,
            color,
            typeLabel: label,
            shortLabel: label.replace(/^ลา/, '') || label,
            isPending: lv.status !== 'approved',
            statusLabel: LEAVE_STATUS[lv.status] || lv.status,
            timeText: time,
            rangeText: sIso === eIso ? this.shortDate(s) : `${this.shortDate(s)} – ${this.shortDate(e)}`
          })
        }
      }
      return map
    },
    worksByDay() {
      const map = {}
      for (const w of this.works) {
        const iso = String(w.work_date).slice(0, 10)
        if (!map[iso]) map[iso] = []
        map[iso].push(w)
      }
      for (const list of Object.values(map)) list.sort((a, b) => String(a.start_time).localeCompare(String(b.start_time)))
      return map
    },
    gridDays() {
      const days = []
      for (let d = new Date(this.range.start); d <= this.range.end; d.setDate(d.getDate() + 1)) {
        const date = new Date(d)
        const iso = ymd(date)
        const weekend = date.getDay() === 0 || date.getDay() === 6
        const holiday = this.holidayMap[iso] || null
        days.push({
          iso, date, weekend, holiday,
          off: weekend || holiday !== null,
          inMonth: date.getMonth() === this.month.getMonth(),
          leaves: this.leavesByDay[iso] || [],
          works: this.worksByDay[iso] || []
        })
      }
      return days
    },
    // วันในเดือนนี้ที่มีอะไรให้ดู (มุมมองรายการ)
    agenda() {
      return this.gridDays.filter(d => d.inMonth && (d.holiday || d.leaves.length || d.works.length))
    },
    selectedDay() {
      return this.gridDays.find(d => d.iso === this.selectedIso) || null
    },
    summary() {
      const inMonth = this.gridDays.filter(d => d.inMonth)
      const leaveIds = new Set(inMonth.flatMap(d => d.leaves.map(lv => lv.id)))
      // วันลาในเดือนนี้: ใบที่อยู่ในเดือนเดียวใช้จำนวนวันจริงของใบ (รวมครึ่งวัน) ใบคร่อมเดือนนับวันทำงานที่ตกในเดือนนี้
      let leaveDays = 0
      const monthStart = ymd(this.month)
      const monthEnd = ymd(new Date(this.month.getFullYear(), this.month.getMonth() + 1, 0))
      for (const lv of this.leaves) {
        if (!leaveIds.has(lv.id)) continue
        const s = ymd(new Date(lv.start_datetime))
        const e = ymd(new Date(lv.end_datetime))
        if (s >= monthStart && e <= monthEnd) leaveDays += Number(lv.total_days) || 0
        else leaveDays += inMonth.filter(d => d.leaves.some(x => x.id === lv.id)).length
      }
      return {
        workDays: inMonth.filter(d => d.works.length).length,
        advanceDays: inMonth.filter(d => d.works.length && d.iso > this.todayIso).length,
        leaveDays,
        pendingLeaves: this.leaves.filter(lv => leaveIds.has(lv.id) && lv.status !== 'approved').length
      }
    }
  },
  watch: {
    userId: { immediate: true, handler() { this.load() } },
    month() { this.load() }
  },
  methods: {
    isOff(d) {
      return d.getDay() === 0 || d.getDay() === 6 || this.holidayMap[ymd(d)] !== undefined
    },
    async loadShared() {
      const jobs = []
      if (!shared.holidays) jobs.push(axios.get('/api/leave/holidays', { silent: true }).then(r => { shared.holidays = r.data || [] }))
      if (!shared.leaveTypes) jobs.push(axios.get('/api/leave/leave-types', { silent: true }).then(r => { shared.leaveTypes = r.data || [] }))
      if (!shared.statuses) jobs.push(axios.get('/api/settings/statuses', { silent: true }).then(r => { shared.statuses = r.data || [] }).catch(() => { shared.statuses = [] }))
      await Promise.all(jobs)
      // วันหยุดชุดเดียวกับปฏิทินแจ้งลา (ตาราง holidays ที่ตั้งในหน้าจัดการการลา)
      this.holidayMap = Object.fromEntries((shared.holidays || []).map(h => [String(h.holiday_date).slice(0, 10), h.description || 'วันหยุด']))
      this.leaveTypeMap = Object.fromEntries((shared.leaveTypes || []).map(t => [t.value, t]))
      this.statusMap = Object.fromEntries((shared.statuses || []).map(s => [s.value, s.label]))
    },
    async load() {
      if (!this.userId) return
      const seq = ++this.requestSeq
      const from = ymd(this.range.start)
      const to = ymd(this.range.end)
      this.loading = true
      this.loadError = ''
      try {
        const [, works, leaves] = await Promise.all([
          this.loadShared(),
          axios.get('/api/daily-work', { params: { user_id: this.userId, from, to }, silent: true }),
          axios.get('/api/leave', { params: { user_id: this.userId, from, to }, silent: true })
        ])
        if (seq !== this.requestSeq) return
        // กรองซ้ำฝั่งหน้าเว็บด้วย (backend รุ่นก่อนไม่รู้จักตัวกรอง จะส่งของทุกคนมา)
        this.works = (works.data || []).filter(w => Number(w.user_id) === Number(this.userId) && w.work_status !== 'cancelled' &&
          String(w.work_date).slice(0, 10) >= from && String(w.work_date).slice(0, 10) <= to)
        this.leaves = (leaves.data || []).filter(lv => Number(lv.user_id) === Number(this.userId) && LEAVE_STATUS[lv.status] &&
          ymd(new Date(lv.end_datetime)) >= from && ymd(new Date(lv.start_datetime)) <= to)
      } catch {
        if (seq === this.requestSeq) this.loadError = 'โหลดปฏิทินไม่สำเร็จ ลองเปิดใหม่อีกครั้ง'
      } finally {
        if (seq === this.requestSeq) this.loading = false
      }
    },
    shiftMonth(n) {
      this.month = new Date(this.month.getFullYear(), this.month.getMonth() + n, 1)
      this.selectedIso = ymd(this.month.getMonth() === new Date().getMonth() && this.month.getFullYear() === new Date().getFullYear() ? new Date() : this.month)
    },
    goToday() {
      const now = new Date()
      this.month = new Date(now.getFullYear(), now.getMonth(), 1)
      this.selectedIso = ymd(now)
    },
    statusLabel(value) {
      if (value === 'cancelled') return 'ยกเลิก'
      // ชื่อจากหน้าตั้งค่าสถานะงานก่อน — รหัสมาตรฐานที่ไม่ได้ตั้งไว้ใช้ชื่อไทยสำรอง (ไม่ให้ขึ้นเป็นรหัส in_progress)
      const fallback = { pending: 'รอดำเนินการ', in_progress: 'กำลังดำเนินการ', completed: 'เสร็จสิ้น' }
      const label = this.statusMap[value] || fallback[value]
      return label ? label.replace(/[\u{1F000}-\u{1FFFF}]|[\u{2600}-\u{27BF}]|[\u{2300}-\u{23FF}]|[\u{2B50}]|[\u{203C}-\u{3299}]/gu, '').trim() : value
    },
    stepNames(w) {
      const names = Array.isArray(w.steps_data) && w.steps_data.length ? w.steps_data.map(s => s.step_name) : [w.step_name]
      return names.filter(Boolean).join(', ')
    },
    // ลงงานไว้ก่อนถึงวันจริง (วันที่บันทึก < วันที่ทำงาน)
    loggedEarly(w) {
      return w.created_at && ymd(new Date(w.created_at)) < String(w.work_date).slice(0, 10)
    },
    leaveStyle(lv) {
      return lv.isPending
        ? { borderColor: lv.color, color: this.$accessibleText(lv.color) }
        : { backgroundColor: this.$accessibleBg(lv.color) }
    },
    dayAriaLabel(day) {
      const parts = [this.longDate(day.date)]
      if (day.holiday) parts.push(`วันหยุด ${day.holiday}`)
      day.leaves.forEach(lv => parts.push(`${lv.typeLabel} ${lv.statusLabel}`))
      if (day.works.length) {
        const names = day.works.map(w => [w.so_number, w.task_name].filter(Boolean).join(' ')).join(', ')
        parts.push(`${day.iso > this.todayIso ? 'ลงงานล่วงหน้า' : 'ลงงาน'} ${day.works.length} รายการ: ${names}`)
      }
      return parts.join(', ')
    },
    setView(v) {
      this.view = v
      try { localStorage.setItem(VIEW_KEY, v) } catch { /* storage ใช้ไม่ได้ */ }
    },
    // จำนวนแถวงานที่ใส่ในช่องวันได้ (ช่องมีวันหยุด/ใบลาแล้วเหลือที่น้อยลง)
    workLines(day) {
      return Math.max(1, 2 - (day.leaves.length ? 1 : 0) - (day.holiday ? 1 : 0))
    },
    workTitle(w) {
      return [
        `${this.hhmm(w.start_time)}–${this.hhmm(w.end_time)}`,
        [w.so_number, w.task_name || 'ไม่ระบุโครงการ'].filter(Boolean).join(' '),
        this.stepNames(w),
        w.location
      ].filter(Boolean).join(' · ')
    },
    dowShort(d) { return ['อา', 'จ', 'อ', 'พ', 'พฤ', 'ศ', 'ส'][d.getDay()] },
    hhmm(t) { return String(t || '').slice(0, 5) },
    hm(d) { return `${pad(d.getHours())}:${pad(d.getMinutes())}` },
    fmt(n) { return parseFloat((Number(n) || 0).toFixed(2)) },
    shortDate(d) { return `${d.getDate()} ${THAI_MONTHS_SHORT[d.getMonth()]}` },
    longDate(d) { return `${THAI_DAYS[d.getDay()]} ${d.getDate()} ${THAI_MONTHS[d.getMonth()]} ${d.getFullYear() + 543}` },
    shortDateTime(v) { const d = new Date(v); return `${this.shortDate(d)} ${String(d.getFullYear() + 543).slice(2)} ${this.hm(d)}` }
  }
}
</script>

<style scoped>
.schedule {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
}

.sc-head {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.25rem;
}

.sc-title {
  font-weight: 600;
  color: #1e293b;
  min-width: 9.5rem;
  text-align: center;
}

/* ปุ่มสลับ ปฏิทิน / รายการ */
.sc-view {
  margin-left: auto;
  display: inline-flex;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  overflow: hidden;
}

.sc-view button {
  border: none;
  background: #ffffff;
  color: #334155;
  padding: 0.3rem 0.65rem;
  font: inherit;
  font-size: max(0.82rem, var(--min-fs));
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
}

.sc-view button + button {
  border-left: 1px solid #cbd5e1;
}

.sc-view button.active {
  background: #2563eb;
  color: #ffffff;
}

.sc-view button:focus-visible {
  outline: 2px solid #2563eb;
  outline-offset: -2px;
}

.sc-summary {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem 0.9rem;
  font-size: max(0.85rem, var(--min-fs));
  color: #475569;
}

.sc-summary b {
  color: #1e293b;
}

.sum-advance b {
  color: #047857;
}

.sum-pending b {
  color: #92400e;
}

.sc-grid-wrap {
  position: relative;
}

.sc-grid {
  display: grid;
  grid-template-columns: repeat(7, minmax(0, 1fr));
  gap: 3px;
}

.sc-dow {
  text-align: center;
  font-size: max(0.78rem, var(--min-fs));
  font-weight: 600;
  color: #475569;
  padding: 0.15rem 0;
}

.sc-dow.weekend {
  color: #b91c1c;
}

.sc-day {
  display: flex;
  flex-direction: column;
  align-items: stretch;
  gap: 2px;
  min-height: 5.4rem;
  min-width: 0;
  padding: 3px;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  background: #ffffff;
  text-align: left;
  cursor: pointer;
  font: inherit;
  color: #1e293b;
  overflow: hidden;
}

.sc-day:hover {
  border-color: #94a3b8;
}

.sc-day:focus-visible {
  outline: 2px solid #2563eb;
  outline-offset: 1px;
}

.sc-day.other {
  background: #f8fafc;
  color: #64748b;
}

.sc-day.off {
  background: #fef2f2;
}

.sc-day.off .sc-num {
  color: #b91c1c;
}

.sc-day.today .sc-num {
  background: #2563eb;
  color: #ffffff;
  border-radius: 999px;
  padding: 0 0.35rem;
}

.sc-day.selected {
  border: 2px solid #2563eb;
  padding: 2px;
}

.sc-num {
  align-self: flex-start;
  font-size: max(0.8rem, var(--min-fs));
  font-weight: 600;
  line-height: 1.4;
}

.sc-holiday,
.sc-leave,
.sc-work,
.sc-more {
  display: block;
  font-size: max(0.7rem, var(--min-fs));
  line-height: 1.3;
  border-radius: 4px;
  padding: 0 3px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.sc-holiday {
  color: #b91c1c;
}

.sc-leave {
  color: #ffffff;
  font-weight: 600;
  border: 1px solid transparent;
}

.sc-leave.pending {
  background: #ffffff;
  border: 1.5px dashed;
}

/* งาน: แถบซ้ายสี + SO ตัวหนา — ฟ้า = ลงงานแล้ว, เขียว = ลงล่วงหน้า / ชื่องานได้ 2 บรรทัด */
.sc-work {
  white-space: normal;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow-wrap: anywhere;
  background: #eff6ff;
  color: #1e3a8a;
  border-left: 3px solid #3b82f6;
  border-radius: 3px;
}

.sc-work.advance {
  background: #ecfdf5;
  color: #064e3b;
  border-left-color: #059669;
}

.sc-so {
  font-weight: 700;
}

.sc-more {
  color: #475569;
  font-weight: 600;
}

.sc-dots {
  display: none;
  gap: 3px;
  flex-wrap: wrap;
}

.dot {
  width: 8px;
  height: 8px;
  border-radius: 999px;
  border: 2px solid transparent;
}

.dot.pending {
  border-style: dashed;
}

.dot-work {
  background: #3b82f6;
}

.dot-advance {
  background: #10b981;
  border-color: #047857;
}

.sc-loading {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  background: rgba(255, 255, 255, 0.7);
  color: #334155;
  border-radius: 6px;
}

.sc-legend {
  display: flex;
  flex-wrap: wrap;
  gap: 0.3rem 0.9rem;
  font-size: max(0.75rem, var(--min-fs));
  color: #475569;
}

.sc-legend span {
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
}

.lg {
  display: inline-block;
  width: 14px;
  height: 10px;
  border-radius: 3px;
}

.lg-off {
  background: #fef2f2;
  border: 1px solid #fca5a5;
}

.lg-leave {
  background: #6366f1;
}

.lg-leave-pending {
  background: #ffffff;
  border: 1.5px dashed #6366f1;
}

.lg-work {
  background: #eff6ff;
  border-left: 3px solid #3b82f6;
}

.lg-advance {
  background: #ecfdf5;
  border-left: 3px solid #059669;
}

.sc-error {
  margin: 0;
  color: #b91c1c;
  font-size: max(0.85rem, var(--min-fs));
}

.sc-detail {
  border-top: 1px solid #e2e8f0;
  padding-top: 0.6rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.sd-title {
  font-weight: 600;
  color: #1e293b;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.4rem;
}

.sd-tag {
  font-size: max(0.75rem, var(--min-fs));
  font-weight: 600;
  border-radius: 999px;
  padding: 0.05rem 0.55rem;
}

.sd-tag-off {
  background: #fef2f2;
  color: #b91c1c;
  border: 1px solid #fecaca;
}

.sd-tag-advance {
  background: #d1fae5;
  color: #065f46;
  border: 1px solid #6ee7b7;
}

.sd-empty {
  color: #64748b;
  font-size: max(0.85rem, var(--min-fs));
}

.sd-item {
  border: 1px solid #e2e8f0;
  border-left: 4px solid #3b82f6;
  border-radius: 6px;
  padding: 0.45rem 0.6rem;
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
  font-size: max(0.85rem, var(--min-fs));
}

.sd-work.advance {
  border-left-color: #059669;
}

.sd-line {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.4rem;
}

.sd-badge {
  color: #ffffff;
  font-weight: 600;
  border-radius: 4px;
  padding: 0.05rem 0.5rem;
}

.sd-time {
  color: #334155;
  font-weight: 600;
}

.sd-status {
  font-size: max(0.75rem, var(--min-fs));
  border-radius: 999px;
  padding: 0.05rem 0.5rem;
  background: #f1f5f9;
  color: #334155;
}

.sd-status.st-approved {
  background: #dcfce7;
  color: #166534;
}

.sd-status.st-pending,
.sd-status.st-pending_level2,
.sd-status.st-cancel {
  background: #fef3c7;
  color: #92400e;
}

.sd-project {
  font-weight: 600;
  color: #1e293b;
}

.sd-so {
  font-weight: 500;
  color: #475569;
}

.sd-sub {
  color: #475569;
}

.sd-sub i {
  font-size: max(0.75rem, var(--min-fs));
}

.sd-desc {
  color: #334155;
  white-space: pre-line;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.sd-logged {
  font-size: max(0.75rem, var(--min-fs));
}

/* มุมมองรายการ */
.sc-list {
  display: flex;
  flex-direction: column;
  gap: 0.45rem;
}

.ag-day {
  display: grid;
  grid-template-columns: 2.8rem minmax(0, 1fr);
  gap: 0.6rem;
  padding: 0.5rem 0.6rem;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  background: #ffffff;
}

.ag-day.today {
  border: 2px solid #2563eb;
  padding: calc(0.5rem - 1px) calc(0.6rem - 1px);
}

.ag-date {
  display: flex;
  flex-direction: column;
  align-items: center;
  line-height: 1.15;
}

.ag-dow {
  font-size: max(0.78rem, var(--min-fs));
  color: #475569;
  font-weight: 600;
}

.ag-num {
  font-size: 1.25rem;
  font-weight: 700;
  color: #1e293b;
}

.ag-day.off .ag-dow,
.ag-day.off .ag-num {
  color: #b91c1c;
}

.ag-items {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
  min-width: 0;
}

.ag-holiday {
  color: #b91c1c;
  font-weight: 600;
  font-size: max(0.85rem, var(--min-fs));
}

.ag-item {
  border-left: 3px solid #3b82f6;
  padding: 0.1rem 0 0.1rem 0.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.1rem;
  font-size: max(0.85rem, var(--min-fs));
  min-width: 0;
}

.ag-work.advance {
  border-left-color: #059669;
}

.ag-line {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 0.15rem 0.4rem;
}

.ag-time {
  font-weight: 600;
  color: #334155;
}

.ag-so {
  color: #1e3a8a;
}

.ag-work.advance .ag-so {
  color: #064e3b;
}

.ag-task {
  color: #1e293b;
  overflow-wrap: anywhere;
}

.ag-sub {
  color: #475569;
  font-size: max(0.8rem, var(--min-fs));
}

.ag-desc {
  color: #334155;
  font-size: max(0.8rem, var(--min-fs));
  white-space: pre-line;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

/* จอแคบ: ช่องวันเล็ก ใช้จุดสีแทนข้อความ (รายละเอียดดูด้านล่างเมื่อแตะวัน หรือใช้มุมมองรายการ) */
@media (max-width: 560px) {
  .sc-day {
    min-height: 2.9rem;
    align-items: center;
  }

  .sc-num {
    align-self: center;
  }

  .sc-holiday,
  .sc-leave,
  .sc-work,
  .sc-more {
    display: none;
  }

  /* ปุ่มสลับมุมมองขึ้นบรรทัดใหม่เต็มความกว้าง (เดิมล้นขอบขวา) */
  .sc-view {
    margin-left: 0;
    width: 100%;
  }

  .sc-view button {
    flex: 1;
    justify-content: center;
    padding: 0.4rem 0.5rem;
  }

  .sc-dots {
    display: flex;
    justify-content: center;
  }
}
</style>
