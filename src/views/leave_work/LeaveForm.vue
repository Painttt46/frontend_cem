<template>
  <div>
    <Card class="form-card">
    <template #content>
      <form @submit.prevent="submitForm" class="leave-form">
        <div class="form-grid">
          <div class="input-group">
            <label for="name" class="input-label">ชื่อ-นามสกุล</label>
            <Dropdown v-if="isLevel2Approver" id="name" v-model="selectedLeaveUser" :options="allUsersForLeave" 
              optionLabel="displayName" class="corporate-dropdown" placeholder="เลือกพนักงาน"
              :filter="true" filterPlaceholder="ค้นหาชื่อ..." @change="onLeaveUserChange" />
            <InputText v-else id="name" :value="currentUserName" readonly class="corporate-input readonly-field" />
          </div>

          <div class="input-group">
            <label for="position" class="input-label">ตำแหน่ง</label>
            <InputText id="position" :value="leaveUserPosition" readonly class="corporate-input readonly-field" />
          </div>

          <div class="input-group">
            <label for="leaveType" class="input-label">ประเภทการลา *</label>
            <Dropdown v-model="formData.leaveType" :options="leaveTypesWithQuota" optionLabel="label" optionValue="value"
              :optionDisabled="optionDisabled" class="corporate-dropdown" required @change="onLeaveTypeChange">
              <template #option="slotProps">
                <div class="leave-type-option" :class="{ 'disabled-option': slotProps.option.disabled }">
                  <div class="leave-type-main">
                    <span>{{ slotProps.option.label }}</span>
                    <span v-if="slotProps.option.disabled" class="quota-status">หมดโควต้า</span>
                  </div>
                  <small v-if="slotProps.option.advance_days > 0" class="advance-hint">
                    ต้องลาล่วงหน้า {{ slotProps.option.advance_days }} วัน
                  </small>
                </div>
              </template>
            </Dropdown>
            <small v-if="selectedLeaveTypeAdvanceDays > 0" class="advance-days-warning">
              <i class="pi pi-info-circle"></i> ต้องลาล่วงหน้าอย่างน้อย {{ selectedLeaveTypeAdvanceDays }} วัน (เริ่มลาได้ตั้งแต่ {{ formatMinDate }})
            </small>
          </div>

          <!-- Quota Display -->
          <div class="quota-display" :class="{ 'quota-placeholder': !selectedQuota }">
            <div v-if="selectedQuota" class="quota-info">
              <span class="quota-label">โควต้าใช้ได้{{ quotaYearLabel }}:</span>
              <span class="quota-value" :class="getQuotaClass(selectedQuota.availableDays)">
                {{ fmtDays(selectedQuota.availableDays) }} วัน ({{ fmtDays(selectedQuota.availableHours) }} ชม.)
              </span>
              <span class="quota-total">
                (จาก {{ fmtDays(selectedQuota.quota) }} วัน / {{ fmtDays(selectedQuota.quotaHours) }} ชม.<template v-if="selectedQuota.pendingDays > 0"> · ใบที่รออนุมัติ {{ fmtDays(selectedQuota.pendingDays) }} วัน</template>)
              </span>
            </div>
            <div v-else class="quota-placeholder-text">
              เลือกประเภทการลาเพื่อดูโควต้า
            </div>
          </div>

          <div class="input-group">
            <label for="startDateTime" class="input-label">วันเวลาเริ่มลา *</label>
            <div class="datetime-picker">
              <Calendar v-model="formData.startDate" dateFormat="dd/mm/yy"
                :key="'start-' + formData.leaveType" :disabled="!formData.leaveType"
                class="corporate-input date-only advance-calendar" :manualInput="false" required
                :minDate="minStartDate" :disabledDates="disabledDates" :disabledDays="disabledDays" placeholder="เลือกวันที่"
                :viewDate="formData.startDate || calendarViewDate"
                @date-select="updateStartDateTime">
                <template #date="slotProps">
                  <span :class="getDateClass(slotProps.date)" class="date-cell">
                    {{ slotProps.date.day }}
                  </span>
                </template>
              </Calendar>
              <Dropdown v-model="formData.startTime" :options="allowedTimes" optionLabel="label" optionValue="value"
                class="corporate-input time-dropdown" placeholder="เวลา" :disabled="!formData.leaveType" @change="updateStartDateTime" />
            </div>
            <small class="time-hint">เวลาทำการ: {{ workHours.start_time }}-{{ workHours.lunch_start }}, {{ workHours.lunch_end }}-{{ workHours.end_time }}</small>
          </div>

          <div class="input-group">
            <label for="endDateTime" class="input-label">วันเวลาสิ้นสุดการลา *</label>
            <div class="datetime-picker">
              <Calendar v-model="formData.endDate" dateFormat="dd/mm/yy"
                :key="'end-' + formData.leaveType" :disabled="!formData.leaveType"
                :minDate="formData.startDate || minStartDate" :disabledDates="disabledDates" :disabledDays="disabledDays" class="corporate-input date-only advance-calendar" :manualInput="false" required
                placeholder="เลือกวันที่"
                :viewDate="formData.endDate || formData.startDate || calendarViewDate"
                @date-select="updateEndDateTime">
                <template #date="slotProps">
                  <span :class="getDateClass(slotProps.date)" class="date-cell">
                    {{ slotProps.date.day }}
                  </span>
                </template>
              </Calendar>
              <Dropdown v-model="formData.endTime" :options="allowedTimes" optionLabel="label" optionValue="value"
                class="corporate-input time-dropdown" placeholder="เวลา" :disabled="!formData.leaveType" @change="updateEndDateTime" />
            </div>
            <small class="time-hint">เวลาทำการ: {{ workHours.start_time }}-{{ workHours.lunch_start }}, {{ workHours.lunch_end }}-{{ workHours.end_time }}</small>
          </div>

          <!-- ปุ่มลาครึ่งวัน/เต็มวัน -->
          <div class="input-group full-width">
            <label class="input-label">ลาแบบด่วน</label>
            <div class="quick-leave-buttons">
              <Button type="button" :label="`ลาครึ่งวันเช้า (${workHours.start_time}-${workHours.lunch_start})`"
                :severity="quickLeaveMode === 'half_morning' ? 'success' : 'secondary'"
                :outlined="quickLeaveMode !== 'half_morning'" :disabled="!formData.leaveType"
                @click="setQuickLeave('half_morning')" size="small" />
              <Button type="button" :label="`ลาครึ่งวันบ่าย (${workHours.lunch_end}-${workHours.end_time})`"
                :severity="quickLeaveMode === 'half_afternoon' ? 'success' : 'secondary'"
                :outlined="quickLeaveMode !== 'half_afternoon'" :disabled="!formData.leaveType"
                @click="setQuickLeave('half_afternoon')" size="small" />
              <Button type="button" :label="`ลาเต็มวัน (${workHours.start_time}-${workHours.end_time})`"
                :severity="quickLeaveMode === 'full' ? 'success' : 'secondary'"
                :outlined="quickLeaveMode !== 'full'" :disabled="!formData.leaveType"
                @click="setQuickLeave('full')" size="small" />
            </div>
            <small v-if="!formData.leaveType" class="quick-leave-hint">
              <i class="pi pi-info-circle"></i> เลือกประเภทการลาก่อน จึงจะเลือกวันที่/กดลาแบบด่วนได้
            </small>
            <small v-else-if="!formData.startDate" class="quick-leave-hint">
              <i class="pi pi-info-circle"></i>
              {{ todayBlockedReason() ? `ยังไม่ได้เลือกวันที่ — ${todayBlockedReason()} จึงต้องเลือกวันที่ก่อนกดลาแบบด่วน` : 'ยังไม่ได้เลือกวันที่ — กดปุ่มลาแบบด่วนจะใช้วันนี้' }}
            </small>
            <div v-if="leaveSummary" class="leave-summary">
              <i class="pi pi-calendar"></i>
              <span>{{ leaveSummary.text }}</span>
              <span v-if="leaveSummary.daysBack > 0" class="leave-summary-back">(ย้อนหลัง {{ leaveSummary.daysBack }} วัน)</span>
            </div>
          </div>

          <div class="input-group">
            <label for="totalDays" class="input-label">จำนวนวันลา</label>
            <InputText id="totalDays" :value="calculateDays" readonly class="corporate-input readonly-field" />
          </div>

          <div class="input-group full-width">
            <label for="reason" class="input-label">เหตุผลการลา</label>
            <Textarea id="reason" v-model="formData.reason" rows="3" class="corporate-input" />
          </div>

          <div class="input-group full-width">
            <label class="input-label">แนบเอกสารประกอบ (Attachments)</label>
            <div class="file-upload-wrapper">
              <input ref="fileInput" @change="handleFileUpload" type="file"
                accept=".pdf,.doc,.docx,.jpg,.jpeg,.png,.gif" multiple class="file-input" id="attachments">
              <Button type="button"
                :label="formData.attachments?.length > 0 ? `เลือกแล้ว ${formData.attachments.length} ไฟล์` : 'เลือกไฟล์'"
                icon="pi pi-upload" severity="secondary" outlined @click="$refs.fileInput.click()" />
            </div>
            <div v-if="formData.attachments?.length > 0" class="file-list">
              <div v-for="(file, index) in formData.attachments" :key="index" class="file-item">
                <i class="pi pi-file"></i>
                <span class="file-name">{{ file.name }}</span>
                <Button icon="pi pi-times" severity="danger" text size="small" @click="removeFile(index)" />
              </div>
            </div>
          </div>

          <div class="input-group">
            <label for="delegationOption" class="input-label">มอบหมายงานระหว่างลา *</label>
            <Dropdown v-model="formData.delegationOption" :options="delegationOptions" optionLabel="label"
              optionValue="value" class="corporate-dropdown" required />
          </div>

          <template v-if="formData.delegationOption === 'yes'">
            <div class="input-group">
              <label for="delegateUser" class="input-label">ชื่อผู้รับผิดชอบงานแทน *</label>
              <AutoComplete 
                v-model="selectedDelegate" 
                :suggestions="filteredUsers" 
                @complete="searchUsers" 
                @item-select="onDelegateSelect"
                @dropdown-click="showAllUsers"
                optionLabel="displayName" 
                placeholder="ค้นหาหรือเลือกพนักงาน..." 
                class="corporate-input"
                :dropdown="true"
                :forceSelection="true"
                :scrollHeight="200"
                required
              >
                <template #option="slotProps">
                  <div class="user-option">
                    <div class="user-name">{{ slotProps.option.displayName }}</div>
                    <div class="user-role">{{ slotProps.option.position }} - {{ slotProps.option.department }}</div>
                  </div>
                </template>
              </AutoComplete>
            </div>

            <div class="input-group">
              <label for="delegatePosition" class="input-label">ตำแหน่ง</label>
              <InputText 
                id="delegatePosition" 
                :value="formData.delegatePosition" 
                readonly 
                class="corporate-input readonly-field" 
              />
            </div>

            <div class="input-group">
              <label for="delegateDepartment" class="input-label">แผนก</label>
              <InputText 
                id="delegateDepartment" 
                :value="formData.delegateDepartment" 
                readonly 
                class="corporate-input readonly-field" 
              />
            </div>
            <div class="input-group full-width">
              <label for="delegateContact" class="input-label">ช่องทางติดต่อผู้รับผิดชอบงานแทน *</label>
              <InputText id="delegateContact" v-model="formData.delegateContact"
                placeholder="เบอร์โทร, อีเมล, หรือช่องทางอื่นๆ" required class="corporate-input" />
            </div>

            <div class="input-group full-width">
              <label for="workDetails" class="input-label">รายละเอียดงานที่มอบหมาย *</label>
              <Textarea id="workDetails" v-model="formData.workDetails" rows="4" 
                placeholder="ระบุรายละเอียดงานที่ต้องดำเนินการระหว่างลา..." 
                required class="corporate-input" />
            </div>

          </template>
        </div>

        <Divider />

        <div class="form-actions">
          <Button type="button" label="ล้างข้อมูล" icon="pi pi-refresh" severity="secondary" outlined
            @click="resetForm" />
          <Button type="submit" label="ส่งคำขอลางาน" icon="pi pi-check" severity="success" :loading="submitting" :disabled="submitting || !formData.leaveType" />
        </div>
      </form>
    </template>
  </Card>
  </div>
</template>

<script>
import axios from '@/utils/axiosConfig'
import { formatLeaveDays, formatLeaveHours } from '@/utils/dateUtils'
import AutoComplete from 'primevue/autocomplete'
import Dropdown from 'primevue/dropdown'

export default {
  name: 'LeaveForm',
  components: {
    AutoComplete,
    Dropdown
  },
  async created() {
    await this.loadWorkHours();
    await this.loadLeaveTypes();
    await this.loadUsers();
    await this.loadQuotaData();
    await this.loadHolidays();
    await this.checkLevel2Approver();
    // Initialize with limited users
    this.filteredUsers = this.users.slice(0, this.maxDisplayUsers);
  },
  data() {
    return {
      isLevel2Approver: false,
      selectedLeaveUser: null,
      allUsersForLeave: [],
      calendarViewDate: new Date(),
      formData: {
        leaveType: '',
        startDate: null,
        startTime: null,
        endDate: null,
        endTime: null,
        startDateTime: null,
        endDateTime: null,
        reason: '',
        delegationOption: 'no',
        delegateName: '',
        delegatePosition: '',
        delegateDepartment: '',
        delegateContact: '',
        workDetails: '',
        attachments: [],
        quickLeave: null
      },
      allowedTimes: [],
      leaveTypes: [],
      delegationOptions: [
        { label: 'ไม่มีการมอบหมายงาน', value: 'no' },
        { label: 'มีการมอบหมายงาน', value: 'yes' }
      ],
      users: [],
      filteredUsers: [],
      selectedDelegate: null,
      maxDisplayUsers: 50,
      // โควตาแยกตามปี { 2026: { ลาพักร้อน: {...} } } — ลาเดือนหน้าที่ข้ามปีต้องดูโควตาปีนั้น (เดิมดูแต่ปีนี้)
      quotaByYear: {},
      holidays: [],
      submitting: false,
      workHours: {
        start_time: '09:00',
        end_time: '18:00',
        lunch_start: '12:00',
        lunch_end: '13:00'
      }
    }
  },
  watch: {
    // เปลี่ยนวันเริ่ม: ลาวันเดียว (หรือยังไม่มีวันสิ้นสุด/วันสิ้นสุดอยู่ก่อนวันเริ่มใหม่) → วันสิ้นสุดขยับตาม
    // ลาหลายวันที่วันเริ่มใหม่ยังไม่เลยวันสิ้นสุด → คงวันสิ้นสุดไว้
    // (เดิมวันสิ้นสุดค้างที่วันเก่า เช่น กดลาเต็มวัน 3 พ.ย. แล้วเปลี่ยนวันเริ่มเป็น 2 พ.ย. → กลายเป็นลา 2 วัน)
    'formData.startDate'(newStart, oldStart) {
      if (newStart) {
        const end = this.formData.endDate
        if (!end || this.isSameDay(end, oldStart) || this.dayStart(end) < this.dayStart(newStart)) {
          this.formData.endDate = new Date(newStart)
        }
      }
      this.updateStartDateTime()
    },
    'formData.endDate'() {
      this.updateEndDateTime()
    },
    quotaYear(year) {
      if (!this.quotaByYear[year]) this.loadQuota([year])
    }
  },
  computed: {
    currentUserName() {
      const firstName = localStorage.getItem('soc_firstname') || ''
      const lastName = localStorage.getItem('soc_lastname') || ''
      return `${firstName} ${lastName}`.trim()
    },
    currentUserRole() {
      return localStorage.getItem('soc_role') || ''
    },
    currentUserPosition() {
      return localStorage.getItem('soc_position') || 'ไม่ระบุตำแหน่ง'
    },
    leaveUserPosition() {
      if (this.isLevel2Approver && this.selectedLeaveUser) {
        return this.selectedLeaveUser.position || 'ไม่ระบุตำแหน่ง'
      }
      return this.currentUserPosition
    },
    selectedLeaveTypeAdvanceDays() {
      if (!this.formData.leaveType || this.formData.leaveType === 'sick' || this.formData.leaveType === 'ลาป่วย') return 0
      const type = this.leaveTypes.find(t => t.value === this.formData.leaveType)
      return type?.advance_days || 0
    },
    // ปุ่มลาด่วนที่ตรงกับวัน/เวลาที่เลือกอยู่จริง (แก้เวลาเองแล้วไฮไลต์หายตาม)
    quickLeaveMode() {
      const { startDate, endDate, startTime, endTime } = this.formData
      if (!startDate || !endDate || !startTime || !endTime) return null
      const w = this.workHours
      const single = this.isSameDay(startDate, endDate)
      if (startTime === w.start_time && endTime === w.end_time) return 'full'
      if (single && startTime === w.start_time && endTime === w.lunch_start) return 'half_morning'
      if (single && startTime === w.lunch_end && endTime === w.end_time) return 'half_afternoon'
      return null
    },
    // สรุปวันลาใต้ปุ่มลาด่วน — ให้เห็นวันที่ชัด ๆ ก่อนส่ง (ย้อนหลังแสดงเป็นสีส้ม)
    leaveSummary() {
      const s = this.formData.startDateTime
      const e = this.formData.endDateTime
      if (!s || !e) return null
      const fmtD = d => new Date(d).toLocaleDateString('th-TH', { weekday: 'short', day: 'numeric', month: 'short', year: 'numeric' })
      const fmtT = d => `${String(d.getHours()).padStart(2, '0')}:${String(d.getMinutes()).padStart(2, '0')}`
      const range = this.isSameDay(s, e)
        ? `${fmtD(s)} ${fmtT(s)}–${fmtT(e)}`
        : `${fmtD(s)} ${fmtT(s)} – ${fmtD(e)} ${fmtT(e)}`
      const typeLabel = this.leaveTypes.find(t => t.value === this.formData.leaveType)?.label
      const modeLabel = { full: 'เต็มวัน', half_morning: 'ครึ่งวันเช้า', half_afternoon: 'ครึ่งวันบ่าย' }[this.quickLeaveMode]
      const daysBack = Math.round((this.dayStart(new Date()) - this.dayStart(s)) / 86400000)
      return { text: [typeLabel, modeLabel, range, this.calculateDays].filter(Boolean).join(' · '), daysBack }
    },
    minStartDate() {
      // ถ้าเป็นผู้อนุมัติขั้นที่ 2 สามารถเลือกวันย้อนหลังได้
      if (this.isLevel2Approver) {
        const pastDate = new Date()
        pastDate.setFullYear(pastDate.getFullYear() - 1) // ย้อนหลังได้ 1 ปี
        pastDate.setHours(0, 0, 0, 0)
        return pastDate
      }

      // ลาป่วย ย้อนหลังได้ 2 วัน
      if (this.formData.leaveType === 'sick' || this.formData.leaveType === 'ลาป่วย') {
        const now = new Date()
        const pastDate = new Date(now.getFullYear(), now.getMonth(), now.getDate() - 2)
        return pastDate
      }
      
      const today = new Date()
      today.setHours(0, 0, 0, 0)
      const advanceDays = this.selectedLeaveTypeAdvanceDays
      if (advanceDays > 0) {
        return this.addWorkingDays(today, advanceDays)
      }
      return today
    },
    holidayDates() {
      return this.holidays.map(h => {
        const d = new Date(h.holiday_date)
        d.setHours(0, 0, 0, 0)
        return d.getTime()
      })
    },
    disabledDates() {
      if (this.isLevel2Approver) return []
      return this.holidays.map(h => new Date(h.holiday_date))
    },
    disabledDays() {
      if (this.isLevel2Approver) return []
      return [0, 6]
    },
    formatMinDate() {
      return this.minStartDate.toLocaleDateString('th-TH', { day: 'numeric', month: 'short', year: 'numeric' })
    },
    calculateDays() {
      if (this.formData.startDateTime && this.formData.endDateTime) {
        const start = new Date(this.formData.startDateTime)
        const end = new Date(this.formData.endDateTime)
        
        const [ws, wsm = 0] = this.workHours.start_time.split(':').map(Number)
        const [we, wem = 0] = this.workHours.end_time.split(':').map(Number)
        const [ls, lsm = 0] = this.workHours.lunch_start.split(':').map(Number)
        const [le, lem = 0] = this.workHours.lunch_end.split(':').map(Number)
        const hoursPerDay = ((ls * 60 + lsm) - (ws * 60 + wsm) + (we * 60 + wem) - (le * 60 + lem)) / 60
        let totalHours = 0
        
        const startDate = new Date(start)
        startDate.setHours(0, 0, 0, 0)
        const endDate = new Date(end)
        endDate.setHours(0, 0, 0, 0)
        
        if (startDate.getTime() === endDate.getTime()) {
          // วันเดียวกัน - คำนวณชั่วโมงตรงๆ (ถ้าไม่ใช่วันหยุด)
          const day = startDate.getDay()
          if (day !== 0 && day !== 6 && !this.holidayDates.includes(startDate.getTime())) {
            totalHours = this.calculateWorkHours(start, end)
          }
        } else {
          // หลายวัน
          const current = new Date(startDate)
          while (current <= endDate) {
            const day = current.getDay()
            const isHoliday = this.holidayDates.includes(current.getTime())
            if (day !== 0 && day !== 6 && !isHoliday) {
              if (current.getTime() === startDate.getTime()) {
                const dayEnd = new Date(current)
                dayEnd.setHours(we, wem, 0, 0)
                totalHours += this.calculateWorkHours(start, dayEnd)
              } else if (current.getTime() === endDate.getTime()) {
                const dayStart = new Date(current)
                dayStart.setHours(ws, wsm, 0, 0)
                totalHours += this.calculateWorkHours(dayStart, end)
              } else {
                totalHours += hoursPerDay
              }
            }
            current.setDate(current.getDate() + 1)
          }
        }
        
        if (!(hoursPerDay > 0)) return 'ตั้งค่าเวลาทำงานไม่ถูกต้อง'
        // ไม่ปัดเศษ: ลาเป็นชั่วโมงจริง (เช่น บ่าย 5 ชม. = 0.625 วัน) — ค่าที่แสดงตรงกับที่ส่งไปตัดโควตา
        const days = Math.round(totalHours / hoursPerDay * 10000) / 10000
        const hoursDisplay = formatLeaveHours(totalHours)
        const daysDisplay = formatLeaveDays(days)
        
        // ถ้าเป็น 0 วัน แสดงว่าเลือกวันหยุด
        if (days === 0 && startDate.getTime() === endDate.getTime()) {
          const day = startDate.getDay()
          if (day === 0 || day === 6) {
            return '0 วัน (วันหยุดสุดสัปดาห์)'
          } else if (this.holidayDates.includes(startDate.getTime())) {
            return '0 วัน (วันหยุดนักขัตฤกษ์)'
          }
        }
        
        return `${daysDisplay} วัน (${hoursDisplay} ชม.)`
      }
      return '0 วัน (0 ชม.)'
    },
    // ปีของวันเริ่มลา (ยังไม่เลือกวัน = ปีนี้) — โควตาที่แสดงและใช้ตรวจเป็นของปีนี้
    quotaYear() {
      return this.formData.startDate ? new Date(this.formData.startDate).getFullYear() : new Date().getFullYear()
    },
    quotaYearLabel() {
      return this.quotaYear === new Date().getFullYear() ? '' : ` ปี ${this.quotaYear + 543}`
    },
    quotaData() {
      return this.quotaByYear[this.quotaYear] || {}
    },
    selectedQuota() {
      return (this.formData.leaveType && this.quotaData[this.formData.leaveType]) || null
    },
    leaveTypesWithQuota() {
      // ปิดประเภทการลาเมื่อ "ใช้ได้" (หักใบรออนุมัติแล้ว) หมดทุกปีที่ยื่นได้ — ปลายปียังเลือกได้ถ้าปีหน้ายังเหลือ
      const years = this.quotaCandidateYears().filter(y => this.quotaByYear[y])
      return this.leaveTypes.map(type => {
        const disabled = years.length > 0 && years.every(y => {
          const quota = this.quotaByYear[y][type.value]
          return quota && quota.availableDays <= 0
        })
        return {
          ...type,
          disabled: disabled
        };
      });
    }
  },
  methods: {
    dayStart(d) {
      const x = new Date(d)
      x.setHours(0, 0, 0, 0)
      return x.getTime()
    },
    isSameDay(a, b) {
      return !!a && !!b && this.dayStart(a) === this.dayStart(b)
    },
    // วันนี้ลาด้วยประเภทที่เลือกได้ไหม — คืนเหตุผลที่ลาไม่ได้ หรือ null
    todayBlockedReason() {
      const today = this.dayStart(new Date())
      if (today < this.dayStart(this.minStartDate)) {
        const type = this.leaveTypes.find(t => t.value === this.formData.leaveType)
        return `${type?.label || 'ประเภทนี้'}ต้องลาล่วงหน้าอย่างน้อย ${this.selectedLeaveTypeAdvanceDays} วันทำการ (เริ่มลาได้ตั้งแต่ ${this.formatMinDate})`
      }
      const blockedDay = this.disabledDays.includes(new Date(today).getDay())
      const blockedDate = this.disabledDates.some(d => this.dayStart(d) === today)
      if (blockedDay || blockedDate) return 'วันนี้เป็นวันหยุด'
      return null
    },
    // Add N working days (Mon-Fri, non-holiday) to a date, counting fromDate itself
    addWorkingDays(fromDate, days) {
      const result = new Date(fromDate)
      let count = 0
      // Count fromDate if it's a working day
      const d0 = result.getDay()
      if (d0 !== 0 && d0 !== 6 && !this.holidayDates.includes(result.getTime())) {
        count++
      }
      while (count < days) {
        result.setDate(result.getDate() + 1)
        const day = result.getDay()
        const isHoliday = this.holidayDates.includes(result.getTime())
        if (day !== 0 && day !== 6 && !isHoliday) {
          count++
        }
      }
      // move one more day so that 'days' working days have fully passed
      result.setDate(result.getDate() + 1)
      return result
    },
    // Check if date is in advance days period (working days)
    isAdvanceDay(dateObj) {
      if (!this.selectedLeaveTypeAdvanceDays || this.isLevel2Approver || this.formData.leaveType === 'sick' || this.formData.leaveType === 'ลาป่วย') return false
      const today = new Date()
      today.setHours(0, 0, 0, 0)
      const checkDate = new Date(dateObj.year, dateObj.month, dateObj.day)
      checkDate.setHours(0, 0, 0, 0)
      if (checkDate <= today) return false
      // Count working days from today (inclusive) up to checkDate (exclusive)
      let workingDays = 0
      const cur = new Date(today)
      while (cur < checkDate) {
        const d = cur.getDay()
        if (d !== 0 && d !== 6 && !this.holidayDates.includes(cur.getTime())) {
          workingDays++
        }
        cur.setDate(cur.getDate() + 1)
      }
      return workingDays < this.selectedLeaveTypeAdvanceDays
    },
    getDateClass(dateObj) {
      const checkDate = new Date(dateObj.year, dateObj.month, dateObj.day)
      checkDate.setHours(0, 0, 0, 0)
      const dayOfWeek = checkDate.getDay()
      // Weekends and holidays always show red
      if (dayOfWeek === 0 || dayOfWeek === 6 || this.holidayDates.includes(checkDate.getTime())) {
        return 'holiday-date'
      }
      if (this.isAdvanceDay(dateObj)) {
        return 'advance-day-blocked'
      }
      return ''
    },
    // รวม date + time เป็น DateTime
    updateStartDateTime() {
      if (this.formData.startDate) {
        // ถ้ายังไม่ได้เลือกเวลา ใช้เวลาเริ่มงาน
        if (!this.formData.startTime) {
          this.formData.startTime = this.workHours.start_time
        }
        const [hours, minutes] = this.formData.startTime.split(':').map(Number)
        const date = new Date(this.formData.startDate)
        date.setHours(hours, minutes, 0, 0)
        this.formData.startDateTime = date
      }
    },
    updateEndDateTime() {
      if (this.formData.endDate) {
        // ถ้ายังไม่ได้เลือกเวลา ใช้เวลาเลิกงาน
        if (!this.formData.endTime) {
          this.formData.endTime = this.workHours.end_time
        }
        const [hours, minutes] = this.formData.endTime.split(':').map(Number)
        const date = new Date(this.formData.endDate)
        date.setHours(hours, minutes, 0, 0)
        this.formData.endDateTime = date
      }
    },
    
    // คำนวณชั่วโมงทำงานระหว่างสองเวลา (ใช้ workHours ของ role)
    calculateWorkHours(start, end) {
      // คำนวณเป็นนาทีเพื่อหลีกเลี่ยง floating point error
      const startMinutes = start.getHours() * 60 + start.getMinutes()
      const endMinutes = end.getHours() * 60 + end.getMinutes()
      
      const [ws, wsm = 0] = this.workHours.start_time.split(':').map(Number)
      const [we, wem = 0] = this.workHours.end_time.split(':').map(Number)
      const [ls, lsm = 0] = this.workHours.lunch_start.split(':').map(Number)
      const [le, lem = 0] = this.workHours.lunch_end.split(':').map(Number)
      
      const wsMin = ws * 60 + wsm, weMin = we * 60 + wem, lsMin = ls * 60 + lsm, leMin = le * 60 + lem
      let minutes = 0
      // ช่วงเช้า
      const morningStart = Math.max(startMinutes, wsMin)
      const morningEnd = Math.min(endMinutes, lsMin)
      if (morningEnd > morningStart) {
        minutes += morningEnd - morningStart
      }
      // ช่วงบ่าย
      const afternoonStart = Math.max(startMinutes, leMin)
      const afternoonEnd = Math.min(endMinutes, weMin)
      if (afternoonEnd > afternoonStart) {
        minutes += afternoonEnd - afternoonStart
      }
      return Math.max(0, minutes / 60)
    },
    
    async loadLeaveTypes() {
      try {
        const response = await axios.get('/api/leave/leave-types');
        this.leaveTypes = response.data;
      } catch (error) {
        
        // Fallback to default types if API fails
        this.leaveTypes = [
          { label: 'ลาป่วย', value: 'sick' },
          { label: 'ลากิจ', value: 'personal' },
          { label: 'ลาพักร้อน', value: 'vacation' }
        ];
      }
    },
    optionDisabled(option) {
      return option.disabled;
    },

    // ปีที่ยื่นลาได้: ปีนี้ ปีหน้า (ลาล่วงหน้าข้ามปี) และปีก่อนสำหรับผู้อนุมัติขั้น 2 (ยื่นย้อนหลังแทนพนักงาน)
    quotaCandidateYears() {
      const y = new Date().getFullYear()
      return this.isLevel2Approver ? [y - 1, y, y + 1] : [y, y + 1]
    },
    quotaUserId() {
      if (this.isLevel2Approver) return this.selectedLeaveUser?.id || null
      return localStorage.getItem('soc_user_id')
    },
    fmtDays(n) {
      return parseFloat((Number(n) || 0).toFixed(2))
    },
    // โหลดโควตาของปีที่ระบุ (ของพนักงานที่กำลังยื่นให้) แล้วเก็บแยกตามปี
    async loadQuota(years) {
      const userId = this.quotaUserId()
      if (!userId) return
      const results = await Promise.all(years.map(year =>
        axios.get(`/api/leave/quota/${userId}`, { params: { year } }).then(r => [year, r.data])
      ))
      if (String(this.quotaUserId()) !== String(userId)) return // เปลี่ยนพนักงานระหว่างโหลด
      const next = { ...this.quotaByYear }
      for (const [year, data] of results) next[year] = data
      this.quotaByYear = next
    },

    async loadQuotaData() {
      try {
        this.quotaByYear = {}
        await this.loadQuota([...new Set([...this.quotaCandidateYears(), this.quotaYear])])
      } catch (error) {
        this.$toast.add({
          severity: 'error',
          summary: 'โหลดโควต้าไม่สำเร็จ',
          detail: 'กรุณารีเฟรชหน้าเว็บ',
          life: 4000
        });
      }
    },

    async loadHolidays() {
      try {
        const response = await axios.get('/api/leave/holidays');
        this.holidays = response.data;
      } catch { /* ignore */ }
    },

    async checkLevel2Approver() {
      try {
        const userId = localStorage.getItem('soc_user_id');
        if (!userId) return;
        const response = await axios.get(`/api/leave/is-level2-approver/${userId}`);
        this.isLevel2Approver = response.data.isLevel2Approver || false;
        if (this.isLevel2Approver) {
          this.allUsersForLeave = this.users.map(u => ({
            ...u,
            displayName: `${u.firstname} ${u.lastname}`.trim()
          }))
          // เพิ่มตัวเองด้วย
          const currentUserRole = localStorage.getItem('soc_role') || 'user'
          const currentUser = {
            id: parseInt(userId),
            displayName: this.currentUserName,
            position: this.currentUserPosition,
            role: currentUserRole
          }
          this.allUsersForLeave.unshift(currentUser)
        }
      } catch { /* ignore */ }
    },

    async loadWorkHours() {
      try {
        const role = localStorage.getItem('soc_role') || 'user';
        const userId = localStorage.getItem('soc_user_id');
        this.workHours = await this.fetchWorkHours(userId, role);
        this.generateAllowedTimes();
      } catch {
        this.workHours = { start_time: '09:00', end_time: '18:00', lunch_start: '12:00', lunch_end: '13:00' };
        this.generateAllowedTimes();
      }
    },

    async fetchWorkHours(userId, role) {
      const fmt = t => t?.substring(0, 5);
      const defaults = { start_time: '09:00', end_time: '18:00', lunch_start: '12:00', lunch_end: '13:00' };
      // เช็ค user-level ก่อน
      if (userId) {
        try {
          const res = await axios.get(`/api/settings/user-work-hours`);
          const found = res.data.find(u => u.user_id === parseInt(userId));
          if (found) return { start_time: fmt(found.start_time), end_time: fmt(found.end_time), lunch_start: fmt(found.lunch_start), lunch_end: fmt(found.lunch_end) };
        } catch { /* fallthrough */ }
      }
      // fallback role
      try {
        const res = await axios.get(`/api/settings/role-work-hours/${role}`);
        return { start_time: fmt(res.data.start_time) || defaults.start_time, end_time: fmt(res.data.end_time) || defaults.end_time, lunch_start: fmt(res.data.lunch_start) || defaults.lunch_start, lunch_end: fmt(res.data.lunch_end) || defaults.lunch_end };
      } catch { return defaults; }
    },

    generateAllowedTimes() {
      // ทุก 30 นาทีในเวลาทำงาน ข้ามช่วงพักเที่ยง (เลือกเวลาเริ่มพัก/เลิกพักได้) — เทียบเป็นนาที รองรับเวลาที่ไม่ลงชั่วโมงพอดี
      const toMin = t => { const [h, m = 0] = t.split(':').map(Number); return h * 60 + m };
      const fmt = n => `${String(Math.floor(n / 60)).padStart(2, '0')}:${String(n % 60).padStart(2, '0')}`;
      const start = toMin(this.workHours.start_time), end = toMin(this.workHours.end_time);
      const lunchStart = toMin(this.workHours.lunch_start), lunchEnd = toMin(this.workHours.lunch_end);
      const set = new Set();
      for (let t = start; t <= end; t += 30) {
        if (t > lunchStart && t < lunchEnd) continue;
        set.add(t);
      }
      // ให้มีเวลาเริ่ม/เลิกพักและเลิกงานเสมอ (ปุ่มลาครึ่งวันใช้ค่าเหล่านี้)
      [lunchStart, lunchEnd, end].forEach(t => { if (t >= start && t <= end) set.add(t) });
      this.allowedTimes = [...set].sort((a, b) => a - b).map(t => ({ label: fmt(t), value: fmt(t) }));
    },

    onLeaveTypeChange() {
      // Clear dates if they're before the new minStartDate
      const minDate = this.minStartDate
      // เปิดปฏิทินที่เดือนปัจจุบัน (ถ้าวันแรกที่เลือกได้อยู่ในอนาคต เช่น ต้องลาล่วงหน้า ค่อยเปิดที่เดือนนั้น)
      // เดิมเปิดที่ minStartDate — ผู้อนุมัติชั้น 2 ย้อนหลังได้ 1 ปี ปฏิทินจึงเปิดที่ "เดือนเดียวกันของปีที่แล้ว"
      // กดวันที่ตามความเคยชินแล้วได้ใบลาผิดปี (เช่น 16 ต.ค. 2568 แทน 2569 — ใบ #286, #293, #369, #371 บน production)
      const todayStart = new Date()
      todayStart.setHours(0, 0, 0, 0)
      this.calendarViewDate = minDate > todayStart ? new Date(minDate) : todayStart
      if (this.formData.startDate && new Date(this.formData.startDate) < minDate) {
        this.formData.startDate = null
        this.formData.startTime = null
        this.formData.startDateTime = null
      }
      if (this.formData.endDate && new Date(this.formData.endDate) < minDate) {
        this.formData.endDate = null
        this.formData.endTime = null
        this.formData.endDateTime = null
      }
    },

    async onLeaveUserChange() {
      if (!this.selectedLeaveUser) {
        this.quotaByYear = {}
        return
      }
      try {
        // โหลด work hours ของ user ที่เลือก
        const userRole = this.selectedLeaveUser.role || 'user'
        const userId = this.selectedLeaveUser.id
        this.workHours = await this.fetchWorkHours(userId, userRole)
        this.generateAllowedTimes()
        
        // โหลด quota ของพนักงานที่เลือก (ทุกปีที่ยื่นได้)
        this.quotaByYear = {}
        await this.loadQuota([...new Set([...this.quotaCandidateYears(), this.quotaYear])])
      } catch {
        this.quotaByYear = {}
      }
    },

    getQuotaClass(remainingDays) {
      if (remainingDays <= 0) return 'quota-zero';
      if (remainingDays <= 2) return 'quota-low';
      return 'quota-normal';
    },

    async submitForm() {
      if (this.submitting) return
      // Validate user selection for level 2 approver
      if (this.isLevel2Approver && !this.selectedLeaveUser) {
        this.$toast.add({
          severity: 'error',
          summary: 'กรุณาเลือกพนักงาน',
          detail: 'กรุณาเลือกพนักงานที่ต้องการลาย้อนหลัง',
          life: 4000
        })
        return
      }

      if (!this.formData.leaveType) {
        this.$toast.add({
          severity: 'error',
          summary: 'กรุณากรอกข้อมูล',
          detail: 'เลือกประเภทการลาก่อนส่งคำขอ',
          life: 4000
        })
        return
      }

      // Check quota before submitting — "ใช้ได้" = คงเหลือ − ใบที่ยื่นไว้แล้วแต่ยังไม่อนุมัติ (เดิมไม่หักใบรออนุมัติ จึงยื่นซ้อนจนเกินโควต้าได้)
      const quotaNote = (q) => q.pendingDays > 0
        ? ` (คงเหลือ ${this.fmtDays(q.remainingDays)} วัน หักใบที่รออนุมัติอยู่ ${this.fmtDays(q.pendingDays)} วันแล้ว)`
        : ''
      if (this.selectedQuota && this.selectedQuota.availableDays <= 0) {
        this.$toast.add({
          severity: 'error',
          summary: 'โควต้าหมด',
          detail: `โควต้าการลาประเภทนี้${this.quotaYearLabel}ใช้หมดแล้ว${quotaNote(this.selectedQuota)} กรุณาเลือกประเภทอื่น`,
          life: 5000
        })
        return
      }

      // Check if requested days exceed remaining quota
      const requestedDays = this.calculateTotalDays();
      if (this.formData.startDateTime && this.formData.endDateTime && requestedDays <= 0) {
        this.$toast.add({
          severity: 'error',
          summary: 'ช่วงเวลาไม่มีเวลาทำงาน',
          detail: 'จำนวนวันลาเป็น 0 — ตรวจสอบวันและเวลาเริ่ม-สิ้นสุด (ต้องอยู่ในเวลาทำงาน และไม่ใช่วันหยุด)',
          life: 5000
        })
        return
      }
      const sameYear = !this.formData.startDateTime || !this.formData.endDateTime ||
        new Date(this.formData.startDateTime).getFullYear() === new Date(this.formData.endDateTime).getFullYear()
      if (this.selectedQuota && sameYear && requestedDays > this.selectedQuota.availableDays + 0.0001) {
        this.$toast.add({
          severity: 'error',
          summary: 'เกินโควต้า',
          detail: `ขอลา ${this.fmtDays(requestedDays)} วัน แต่ใช้ได้อีก ${this.fmtDays(this.selectedQuota.availableDays)} วัน${quotaNote(this.selectedQuota)}`,
          life: 5000
        })
        return
      }

      // Check advance days requirement (skip for level 2 approver - can submit retroactive leave)
      if (!this.isLevel2Approver && this.formData.leaveType !== 'sick' && this.formData.leaveType !== 'ลาป่วย') {
        const selectedLeaveType = this.leaveTypes.find(t => t.value === this.formData.leaveType)
        if (selectedLeaveType && selectedLeaveType.advance_days > 0 && this.formData.startDateTime) {
          const today = new Date()
          today.setHours(0, 0, 0, 0)
          const startDate = new Date(this.formData.startDateTime)
          startDate.setHours(0, 0, 0, 0)
          
          let workingDays = 0
          const cur = new Date(today)
          while (cur < startDate) {
            const d = cur.getDay()
            if (d !== 0 && d !== 6 && !this.holidayDates.includes(cur.getTime())) {
              workingDays++
            }
            cur.setDate(cur.getDate() + 1)
          }
          
          if (workingDays < selectedLeaveType.advance_days) {
            this.$toast.add({
              severity: 'error',
              summary: 'ลาล่วงหน้าไม่เพียงพอ',
              detail: `${selectedLeaveType.label} ต้องลาล่วงหน้าอย่างน้อย ${selectedLeaveType.advance_days} วันทำการ (คุณลาล่วงหน้า ${workingDays} วันทำการ)`,
              life: 5000
            })
            return
          }
        }
      }

      if (this.formData.startDateTime && this.formData.endDateTime) {
        if (new Date(this.formData.endDateTime) < new Date(this.formData.startDateTime)) {
          this.$toast.add({
            severity: 'error',
            summary: 'วันที่ไม่ถูกต้อง',
            detail: 'วันสิ้นสุดต้องไม่ก่อนวันเริ่มลา',
            life: 4000
          })
          return
        }
      }

      // วันลาย้อนหลังเกิน 30 วัน หรือคนละปีกับวันนี้ → ให้ยืนยันก่อน (กันเลือกปีผิด)
      if (this.formData.startDateTime) {
        const startDay = new Date(this.formData.startDateTime)
        startDay.setHours(0, 0, 0, 0)
        const todayDay = new Date()
        todayDay.setHours(0, 0, 0, 0)
        const daysBack = Math.round((todayDay - startDay) / 86400000)
        if (daysBack > 30 || startDay.getFullYear() !== todayDay.getFullYear()) {
          const dateText = startDay.toLocaleDateString('th-TH', { day: 'numeric', month: 'long', year: 'numeric' })
          const confirmed = await new Promise(resolve => {
            this.$confirm.require({
              header: 'ตรวจสอบวันที่ลา',
              message: daysBack > 0
                ? `วันเริ่มลาคือ ${dateText} (ย้อนหลัง ${daysBack} วัน) — ถูกต้องหรือไม่?`
                : `วันเริ่มลาคือ ${dateText} (คนละปีกับปีนี้) — ถูกต้องหรือไม่?`,
              icon: 'pi pi-exclamation-triangle',
              acceptLabel: 'ถูกต้อง ส่งคำขอ',
              rejectLabel: 'กลับไปแก้วันที่',
              accept: () => resolve(true),
              reject: () => resolve(false),
              onHide: () => resolve(false)
            })
          })
          if (!confirmed) return
        }
      }

      this.submitting = true
      try {
        // Upload files first if any
        let uploadedFiles = []
        if (this.formData.attachments && this.formData.attachments.length > 0) {
          const formData = new FormData()
          this.formData.attachments.forEach(file => {
            formData.append('files', file)
          })
          
          const uploadResponse = await axios.post('/api/files/upload?type=leave', formData, {
            headers: {
              'Content-Type': 'multipart/form-data'
            },
            timeout: 600000 // 10 นาที สำหรับไฟล์ใหญ่
          })
          uploadedFiles = uploadResponse.data.files
        }

        // Calculate total days
        const totalDays = this.calculateTotalDays();
        
        // Determine user_id - use selected user if level 2 approver, otherwise current user
        const targetUserId = (this.isLevel2Approver && this.selectedLeaveUser) 
          ? this.selectedLeaveUser.id 
          : localStorage.getItem('soc_user_id');
        
        // Prepare data for API
        const leaveData = {
          user_id: targetUserId,
          leave_type: this.formData.leaveType,
          start_datetime: this.formatDateTime(this.formData.startDateTime),
          end_datetime: this.formatDateTime(this.formData.endDateTime),
          total_days: totalDays,
          reason: this.formData.reason || 'ไม่ระบุ',
          has_delegation: this.formData.delegationOption === 'yes',
          delegate_name: this.formData.delegateName || null,
          delegate_position: this.formData.delegatePosition || null,
          delegate_department: this.formData.delegateDepartment || null,
          delegate_contact: this.formData.delegateContact || null,
          work_details: this.formData.workDetails || null,
          attachments: uploadedFiles
        }

        // Send to backend
        const response = await axios.post('/api/leave', leaveData, {
          headers: {
          }
        })
        
        this.$toast.add({
          severity: 'success',
          summary: 'สำเร็จ',
          detail: 'บันทึกคำขอลางานเรียบร้อยแล้ว',
          life: 3000
        })

        this.$emit('submit-leave', response.data)
        this.resetForm()
        
      } catch (error) {
        
        let errorMessage = 'กรุณาลองใหม่อีกครั้ง หรือติดต่อผู้ดูแลระบบ'
        
        if (error.response?.data?.error) {
          errorMessage = error.response.data.error
        }
        
        this.$toast.add({
          severity: 'error',
          summary: 'บันทึกไม่สำเร็จ',
          detail: errorMessage,
          life: 5000
        })
      } finally {
        this.submitting = false
      }
    },
    calculateTotalDays() {
      if (this.formData.startDateTime && this.formData.endDateTime) {
        const start = new Date(this.formData.startDateTime)
        const end = new Date(this.formData.endDateTime)
        
        const [ws, wsm = 0] = this.workHours.start_time.split(':').map(Number)
        const [we, wem = 0] = this.workHours.end_time.split(':').map(Number)
        const [ls, lsm = 0] = this.workHours.lunch_start.split(':').map(Number)
        const [le, lem = 0] = this.workHours.lunch_end.split(':').map(Number)
        const hoursPerDay = ((ls * 60 + lsm) - (ws * 60 + wsm) + (we * 60 + wem) - (le * 60 + lem)) / 60
        let totalHours = 0
        
        const startDate = new Date(start)
        startDate.setHours(0, 0, 0, 0)
        const endDate = new Date(end)
        endDate.setHours(0, 0, 0, 0)
        
        if (startDate.getTime() === endDate.getTime()) {
          const day = startDate.getDay()
          if (day !== 0 && day !== 6 && !this.holidayDates.includes(startDate.getTime())) {
            totalHours = this.calculateWorkHours(start, end)
          }
        } else {
          const current = new Date(startDate)
          while (current <= endDate) {
            const day = current.getDay()
            const isHoliday = this.holidayDates.includes(current.getTime())
            if (day !== 0 && day !== 6 && !isHoliday) {
              if (current.getTime() === startDate.getTime()) {
                const dayEnd = new Date(current)
                dayEnd.setHours(we, wem, 0, 0)
                totalHours += this.calculateWorkHours(start, dayEnd)
              } else if (current.getTime() === endDate.getTime()) {
                const dayStart = new Date(current)
                dayStart.setHours(ws, wsm, 0, 0)
                totalHours += this.calculateWorkHours(dayStart, end)
              } else {
                totalHours += hoursPerDay
              }
            }
            current.setDate(current.getDate() + 1)
          }
        }
        
        if (!(hoursPerDay > 0)) return 0
        const rawDays = totalHours / hoursPerDay
        return Math.round(rawDays * 10000) / 10000
      }
      return 0
    },
    formatDateTime(date) {
      if (!date) return null
      const d = new Date(date)
      const offset = d.getTimezoneOffset() * 60000
      return new Date(d.getTime() - offset).toISOString().slice(0, 19)
    },
    resetForm() {
      this.formData = {
        leaveType: '',
        startDate: null,
        startTime: null,
        endDate: null,
        endTime: null,
        startDateTime: null,
        endDateTime: null,
        reason: '',
        delegationOption: 'no',
        delegateName: '',
        delegatePosition: '',
        delegateDepartment: '',
        delegateContact: '',
        workDetails: '',
        attachments: [],
        quickLeave: null
      }
      this.selectedDelegate = null
      this.selectedLeaveUser = null
      // Reload quota for current user if level 2 approver
      if (this.isLevel2Approver) {
        this.quotaByYear = {}
      } else {
        this.loadQuotaData()
      }
    },
    handleFileUpload(event) {
      const files = Array.from(event.target.files || [])
      event.target.value = '' // reset ให้เลือกไฟล์เดิมซ้ำได้
      files.forEach(file => { if (this.formData.attachments.length < 20) this.formData.attachments.push(file) })
      if (files.length && this.formData.attachments.length >= 20) {
        this.$toast.add({ severity: 'warn', summary: 'แนบได้สูงสุด 20 ไฟล์ต่อรายการ', life: 3000 })
      }
    },
    removeFile(index) {
      this.formData.attachments.splice(index, 1)
    },
    async loadUsers() {
      try {
        const response = await axios.get('/api/users')
        
        if (response.data && Array.isArray(response.data)) {
          // กรองผู้ใช้ปัจจุบันออก
          const currentUserName = this.currentUserName
          this.users = response.data
            .filter(user => {
              const userName = `${user.firstname} ${user.lastname}`.trim()
              return userName !== currentUserName
            })
            .map(user => ({
              ...user,
              displayName: `${user.firstname} ${user.lastname}${user.nickname ? ` (${user.nickname})` : ''}`.trim()
            }))
          this.filteredUsers = this.users.slice(0, this.maxDisplayUsers)
        } else {
          this.setFallbackUsers()
        }
      } catch (error) {
        this.setFallbackUsers()
      }
    },
    setFallbackUsers() {
      this.users = [
        { id: 1, username: 'admin', firstname: 'Admin', lastname: 'User', role: 'admin', displayName: 'Admin User' },
        { id: 2, username: 'hr', firstname: 'HR', lastname: 'Manager', role: 'hr', displayName: 'HR Manager' },
        { id: 3, username: 'john', firstname: 'John', lastname: 'Doe', role: 'user', displayName: 'John Doe' }
      ]
      this.filteredUsers = this.users
    },
    searchUsers(event) {
      const query = event.query.toLowerCase().trim()
      
      if (query === '') {
        // แสดงแค่ 50 คนแรกเมื่อไม่มีการค้นหา
        this.filteredUsers = this.users.slice(0, this.maxDisplayUsers)
      } else {
        // ค้นหาและจำกัดผลลัพธ์
        const filtered = this.users.filter(user => 
          user.displayName.toLowerCase().includes(query) ||
          user.username.toLowerCase().includes(query) ||
          (user.position && user.position.toLowerCase().includes(query)) ||
          (user.department && user.department.toLowerCase().includes(query))
        )
        this.filteredUsers = filtered.slice(0, this.maxDisplayUsers)
      }
    },
    showAllUsers() {
      // แสดงแค่ 50 คนแรกเมื่อคลิก dropdown
      this.filteredUsers = this.users.slice(0, this.maxDisplayUsers)
    },
    onDelegateSelect(event) {
      const user = event.value
      if (user) {
        this.formData.delegateName = user.displayName
        this.formData.delegatePosition = user.position || ''
        this.formData.delegateDepartment = user.department || ''
      }
    },
    // ปุ่มลาด่วน: ตั้ง "เวลา" ตามปุ่ม — วันที่ใช้วันที่ผู้ใช้เลือกไว้ ถ้ายังไม่เลือกใช้วันนี้
    // เดิม: ไม่เลือกวันแล้วกด → ใช้วันแรกที่เลือกได้ (ลาป่วย = ย้อนหลัง 2 วัน, ผู้อนุมัติขั้น 2 = ย้อนหลัง 1 ปี) โดยไม่แจ้ง
    //       และตั้งวันสิ้นสุด = วันเริ่มทุกครั้ง (เลือก 3–5 พ.ย. แล้วกดลาเต็มวัน → เหลือ 1 วัน)
    setQuickLeave(type) {
      if (!this.formData.leaveType) {
        this.$toast.add({ severity: 'warn', summary: 'กรุณาเลือกประเภทการลาก่อน', life: 3000 })
        return
      }

      if (!this.formData.startDate) {
        const blocked = this.todayBlockedReason()
        if (blocked) {
          this.$toast.add({ severity: 'warn', summary: 'กรุณาเลือกวันที่ลาก่อน', detail: `${blocked} — เลือกวันที่ในช่อง "วันเวลาเริ่มลา" แล้วกดปุ่มอีกครั้ง`, life: 6000 })
          return
        }
        const today = new Date(this.dayStart(new Date()))
        this.formData.startDate = today
        this.formData.endDate = new Date(today)
      } else if (type !== 'full') {
        // ลาครึ่งวันมีได้วันเดียว — ถ้าเลือกไว้หลายวัน แจ้งว่าปรับวันสิ้นสุดให้
        if (this.formData.endDate && !this.isSameDay(this.formData.endDate, this.formData.startDate)) {
          const day = new Date(this.formData.startDate).toLocaleDateString('th-TH', { day: 'numeric', month: 'short', year: 'numeric' })
          this.$toast.add({ severity: 'info', summary: 'ลาครึ่งวันใช้ได้วันเดียว', detail: `ปรับวันสิ้นสุดเป็น ${day} (วันเดียวกับวันเริ่ม) แล้ว`, life: 5000 })
        }
        this.formData.endDate = new Date(this.formData.startDate)
      } else if (!this.formData.endDate || this.dayStart(this.formData.endDate) < this.dayStart(this.formData.startDate)) {
        this.formData.endDate = new Date(this.formData.startDate)
      }
      this.formData.quickLeave = type
      
      const startTime = this.workHours.start_time
      const endTime = this.workHours.end_time
      const lunchStart = this.workHours.lunch_start
      const lunchEnd = this.workHours.lunch_end
      
      if (type === 'half_morning') {
        this.formData.startTime = startTime
        this.formData.endTime = lunchStart
      } else if (type === 'half_afternoon') {
        this.formData.startTime = lunchEnd
        this.formData.endTime = endTime
      } else if (type === 'full') {
        this.formData.startTime = startTime
        this.formData.endTime = endTime
      }
      
      this.updateStartDateTime()
      this.updateEndDateTime()
    }
  }
}
</script>

<style scoped>
.quota-display {
  margin-top: 0.5rem;
  padding: 0.75rem;
  background: #f8f9fa;
  border-radius: 6px;
  border-left: 4px solid #007bff;
}

.quota-info {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
}

.quota-label {
  color: #525f70;
  font-weight: 500;
}

.quota-value {
  font-weight: bold;
  font-size: 1rem;
}

.quota-value.quota-normal {
  color: #15803d;
}

.quota-value.quota-low {
  color: #b45309; /* เดิม #ffc107 เหลืองบนพื้นขาว 1.63:1 อ่านไม่ออก → 5.02:1 */
}

.quota-value.quota-zero {
  color: #dc3545;
}

.quota-total {
  color: #525f70;
  font-size: max(0.85rem, var(--min-fs));
}

.form-card {
  box-shadow: none;
  border: 1px solid #e9ecef;
}

.leave-form {
  padding: 1rem;
}

.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
  margin-bottom: 1.5rem;
}

.full-width {
  grid-column: 1 / -1;
}

.input-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.date-range-group {
  display: flex;
  flex-direction: row;
  gap: 1rem;
}

.datetime-picker {
  display: flex;
  gap: 0.5rem;
  width: 100%;
}

.datetime-picker .date-only {
  flex: 1;
}

.datetime-picker .time-dropdown {
  flex: 0 0 100px;
}

:deep(.datetime-picker .p-calendar),
:deep(.datetime-picker .p-dropdown) {
  width: 100% !important;
}

@media (max-width: 768px) {
  .datetime-picker .time-dropdown {
    flex: 0 0 90px;
  }
}

.input-label {
  font-weight: 500;
  color: #495057;
  font-size: 0.9rem;
}

.corporate-input,
.corporate-dropdown {
  border: 2px solid #e9ecef;
  border-radius: 6px;
  padding: 0.75rem;
  font-size: 1rem;
  transition: all 0.3s ease;
}

.corporate-input:focus,
.corporate-dropdown:focus {
  border-color: #28a745;
  box-shadow: none;
}

.readonly-field {
  background: #f8f9fa;
  color: #525f70;
}

.section-divider {
  grid-column: 1 / -1;
  margin: 1rem 0;
  padding: 1rem 0;
  border-top: 2px solid #e9ecef;
}

.section-title {
  margin: 0;
  color: #495057;
  font-size: 1.1rem;
  font-weight: 600;
}

.checkbox-group {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 1rem 0;
}

.checkbox-label {
  font-weight: 600;
  color: #495057;
  font-size: 1rem;
  cursor: pointer;
}

.file-upload-wrapper {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.file-input {
  display: none;
}

.file-list {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  margin-top: 0.75rem;
  padding: 0.75rem;
  background: #f8f9fa;
  border-radius: 6px;
  border: 1px solid #e9ecef;
}

.file-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.5rem;
  background: white;
  border-radius: 4px;
  border: 1px solid #e9ecef;
}

.file-item i {
  color: #525f70;
  font-size: 1rem;
}

.file-name {
  flex: 1;
  font-size: 0.9rem;
  color: #495057;
  word-break: break-all;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
  margin-top: 1.5rem;
}

.form-actions .p-button {
  min-width: 140px;
  padding: 0.75rem 1.5rem;
  font-weight: 500;
}

@media (max-width: 768px) {
  .form-grid {
    grid-template-columns: 1fr;
  }

  .form-actions {
    flex-direction: column;
  }

  .leave-form {
    padding: 0.5rem;
  }

  .corporate-input,
  .corporate-dropdown {
    padding: 0.6rem;
    font-size: 0.9rem;
  }

  .input-label {
    font-size: max(0.85rem, var(--min-fs));
  }

  .checkbox-label {
    font-size: 0.9rem;
  }

  .file-list {
    padding: 0.5rem;
  }

  .file-item {
    padding: 0.4rem;
  }

  .file-name {
    font-size: max(0.85rem, var(--min-fs));
  }
}

/* DateTime input styling */
.datetime-inputs {
  display: flex;
  gap: 0.5rem;
}

.date-input {
  flex: 2;
}

.time-input {
  flex: 1;
}

@media (max-width: 768px) {
  .datetime-inputs {
    flex-direction: column;
    gap: 0.5rem;
  }
  
  .date-input, .time-input {
    flex: 1;
  }
}

@media (max-width: 480px) {
  .leave-form {
    padding: 0.25rem;
  }

  .form-grid {
    gap: 1rem;
  }

  .corporate-input,
  .corporate-dropdown {
    padding: 0.5rem;
    font-size: max(0.85rem, var(--min-fs));
  }

  .input-label {
    font-size: max(0.8rem, var(--min-fs));
  }

  .form-actions .p-button {
    min-width: 100%;
    padding: 0.6rem 1rem;
    font-size: 0.9rem;
  }

  .checkbox-group {
    padding: 0.75rem 0;
  }

  .checkbox-label {
    font-size: max(0.85rem, var(--min-fs));
  }
}

.user-option {
  display: flex;
  flex-direction: column;
  padding: 0.5rem 0;
}

.user-name {
  font-weight: 500;
  color: #495057;
}

.user-role {
  font-size: max(0.875rem, var(--min-fs));
  color: #525f70;
  margin-top: 0.25rem;
}

.corporate-input :deep(.p-autocomplete-panel) {
  max-height: 250px;
  overflow-y: auto;
}

.quota-display {
  margin-top: 0.5rem;
  padding: 0.75rem;
  background: #f8f9fa;
  border-radius: 6px;
  border-left: 4px solid #007bff;
  min-height: 3rem;
  display: flex;
  align-items: center;
}

.quota-info {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
}

.quota-label {
  font-weight: 500;
  color: #495057;
}

.quota-value {
  font-weight: bold;
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
}

.quota-normal {
  background: #d4edda;
  color: #155724;
}

.quota-low {
  background: #fff3cd;
  color: #856404;
}

.quota-zero {
  background: #f8d7da;
  color: #721c24;
}

.quota-total {
  color: #525f70;
  font-size: max(0.85rem, var(--min-fs));
}

.leave-type-option {
  display: flex;
  flex-direction: column;
  padding: 0.5rem 0;
  gap: 0.25rem;
}

.disabled-option {
  background-color: #f8f9fa !important;
  color: #525f70 !important;
  cursor: not-allowed !important;
}

.quota-status {
  font-size: max(0.75rem, var(--min-fs));
  color: #a71d2a;
  font-weight: 500;
  background: #f8d7da;
  padding: 0.2rem 0.4rem;
  border-radius: 3px;
}

.quota-placeholder {
  background: #f8f9fa;
  border-left: 4px solid #dee2e6;
}

.quota-placeholder-text {
  color: #525f70;
  font-style: italic;
  font-size: 0.9rem;
}

.time-hint {
  color: #525f70;
  font-size: max(0.75rem, var(--min-fs));
  margin-top: 0.25rem;
  display: block;
}

.leave-type-main {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
}

.advance-hint {
  display: block;
  font-size: max(0.75rem, var(--min-fs));
  color: #b45309;
  margin-top: 0.25rem;
}

.advance-days-warning {
  display: flex;
  align-items: center;
  gap: 0.25rem;
  color: #b45309;
  font-size: max(0.8rem, var(--min-fs));
  margin-top: 0.5rem;
}

.advance-days-warning i {
  font-size: 0.9rem;
}

.date-cell {
  width: 2.5rem;
  height: 2.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
}

.advance-day-blocked {
  background-color: #a46a07 !important;
  color: #fff !important;
  font-weight: 600;
  cursor: not-allowed;
}

.holiday-date {
  background-color: #d73d3d !important;
  color: #fff !important;
  font-weight: 600;
}

.advance-calendar :deep(.p-datepicker-calendar td) {
  padding: 0.25rem;
}

.quick-leave-buttons {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.quick-leave-buttons .p-button {
  flex: 1;
  min-width: 150px;
}

.quick-leave-hint {
  display: flex;
  align-items: center;
  gap: 0.35rem;
  margin-top: 0.5rem;
  color: #525f70;
  font-size: max(0.8rem, var(--min-fs));
}

.leave-summary {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.4rem;
  margin-top: 0.6rem;
  padding: 0.55rem 0.75rem;
  border: 1px solid #93c5fd;
  border-radius: 8px;
  background: #eff6ff;
  color: #1e3a8a;
  font-size: max(0.875rem, var(--min-fs));
  font-weight: 600;
}

.leave-summary-back {
  color: #b45309;
}

@media (max-width: 768px) {
  .quick-leave-buttons {
    flex-direction: column;
  }
  
  .quick-leave-buttons .p-button {
    width: 100%;
  }
}
</style>
