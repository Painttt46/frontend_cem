<template>
  <div class="leave-management-container">
    
    <!-- Header -->
    <Card class="header-card mb-4">
      <template #content>
        <div class="header-content">
          <Button icon="pi pi-arrow-left" text rounded @click="$router.push('/management')" class="back-btn" />
          <div class="header-title">
            <i class="pi pi-calendar-times"></i>
            <h1>จัดการการลางาน</h1>
          </div>
        </div>
      </template>
    </Card>

    <!-- User Leave Quota Table -->
    <Card>
      <template #content>
        <div class="table-header">
          <h3>โควต้าการลาของพนักงาน</h3>
          <div class="header-actions">
            <Button v-if="canManageHolidays" label="กำหนดวันหยุด" icon="pi pi-calendar" @click="showHolidayDialog = true" severity="warning" />
            <Button v-if="canManageLeaveTypes" label="เพิ่มประเภทการลา" icon="pi pi-plus" @click="showAddLeaveTypeDialog = true" />
          </div>
        </div>
        
        <!-- ช่องค้นหา + ค้นหาขั้นสูง (component กลาง) + ตัวกรองแผนก/ตำแหน่ง -->
        <div class="table-wrapper">
          <EnhancedDataTable :data="filteredUsers" :columns="searchColumns" mobileLayout="scroll"
            searchPlaceholder="ค้นหาชื่อ ชื่อเล่น แผนก ตำแหน่ง..."
            :paginator="true" :rows="10" stripedRows class="p-datatable-sm"
            scrollable scrollHeight="600px" scrollDirection="both">
            <template #extraControls>
              <Dropdown v-model="selectedDepartment" :options="departments" optionLabel="label" optionValue="value"
                        placeholder="ทุกแผนก" class="filter-dropdown" showClear />
              <Dropdown v-model="selectedPosition" :options="positions" optionLabel="label" optionValue="value"
                        placeholder="ทุกตำแหน่ง" class="filter-dropdown" showClear />
            </template>
            <Column field="full_name" header="ชื่อ" :sortable="true" frozen style="min-width: 150px">
              <template #body="{ data }">
                {{ data.firstname }} {{ data.lastname }}{{ data.nickname ? ` (${data.nickname})` : '' }}
              </template>
            </Column>
            <Column field="department" header="แผนก" :sortable="true" frozen style="min-width: 120px" />
            <Column field="position" header="ตำแหน่ง" :sortable="true" frozen style="min-width: 120px" />
            <!-- เรียงตามวันคงเหลือ (คลิกหัวคอลัมน์) — ปุ่มแก้/ลบบนหัวใช้ .stop ไม่ให้คลิกแล้วเรียงไปด้วย -->
            <Column v-for="type in leaveTypes" :key="type.value" :field="`${type.value}_remaining`" sortable style="min-width: 180px">
              <template #header>
                <div class="leave-type-header">
                  <Badge :value="type.label" :style="{ backgroundColor: $accessibleBg(type.color), color: '#fff', fontWeight: 'bold' }" />
                  <div v-if="canManageLeaveTypes" class="leave-type-actions">
                    <Button icon="pi pi-pencil" size="small" text severity="info" @click.stop="editLeaveType(type)" v-tooltip="'แก้ไข'" :aria-label="`แก้ไขประเภท ${type.label}`" />
                    <Button icon="pi pi-trash" size="small" text severity="danger" @click.stop="confirmDeleteLeaveType(type)" v-tooltip="'ลบ'" :aria-label="`ลบประเภท ${type.label}`" />
                  </div>
                </div>
                <small v-if="type.advance_days > 0" class="advance-days-hint">ลาล่วงหน้า {{ type.advance_days }} วัน</small>
              </template>
              <template #body="{ data }">
                <div class="quota-cell">
                  <div class="quota-row">
                    <small>โควต้า:</small>
                    <span class="quota-value">{{ fmtNum(data[`${type.value}_quota`] || 0) }} วัน ({{ fmtNum((data[`${type.value}_quota`] || 0) * 8) }} ชม.)</span>
                    <Button icon="pi pi-pencil" size="small" text @click="editQuota(data, type)" />
                  </div>
                  <small class="remaining">คงเหลือ: {{ fmtNum(data[`${type.value}_remaining`] || 0) }} วัน ({{ fmtNum((data[`${type.value}_remaining`] || 0) * 8) }} ชม.)</small>
                  <small v-if="data[`${type.value}_pending`] > 0" class="pending-quota">รออนุมัติ: {{ fmtNum(data[`${type.value}_pending`]) }} วัน ({{ fmtNum(data[`${type.value}_pending`] * 8) }} ชม.)</small>
                </div>
              </template>
            </Column>
          </EnhancedDataTable>
        </div>
      </template>
    </Card>

    <!-- Add Leave Type Dialog -->
    <Dialog v-model:visible="showAddLeaveTypeDialog" header="เพิ่มประเภทการลาใหม่" :modal="true" :draggable="false" :style="{ width: '90vw', maxWidth: '500px' }">
      <div class="leave-type-form">
        <div class="field">
          <label>ชื่อประเภทการลา *</label>
          <InputText v-model="newLeaveTypeName" placeholder="เช่น ลาบวช, ลาอุปสมบท" class="w-full" />
        </div>
        <div class="field">
          <label>โควต้าเริ่มต้น (ชม./ปี) *</label>
          <InputNumber v-model="newLeaveTypeQuotaHours" :min="0" :max="2920" showButtons class="w-full" suffix=" ชม." :step="1" />
          <small class="field-hint">{{ (newLeaveTypeQuotaHours / 8).toFixed(1) }} วัน (1 วัน = 8 ชม.)</small>
        </div>
        <div class="field">
          <label>ต้องลาล่วงหน้า (วัน)</label>
          <InputNumber v-model="newLeaveTypeAdvanceDays" :min="0" :max="30" showButtons class="w-full" suffix=" วัน" />
          <small class="field-hint">0 = ไม่ต้องลาล่วงหน้า</small>
        </div>
      </div>
      <template #footer>
        <Button label="ยกเลิก" icon="pi pi-times" @click="closeAddDialog" severity="secondary" />
        <Button label="เพิ่ม" icon="pi pi-check" @click="addLeaveType" :loading="adding" />
      </template>
    </Dialog>

    <!-- Edit Leave Type Dialog -->
    <Dialog v-model:visible="showEditLeaveTypeDialog" header="แก้ไขประเภทการลา" :modal="true" :draggable="false" :style="{ width: '90vw', maxWidth: '500px' }">
      <div class="leave-type-form" v-if="editingLeaveTypeData">
        <div class="field">
          <label>ชื่อประเภทการลา</label>
          <InputText v-model="editingLeaveTypeData.label" class="w-full" />
        </div>
        <div class="field">
          <label>สี</label>
          <div class="color-picker-row">
            <div v-for="c in colorOptions" :key="c" 
                 class="color-option" 
                 :style="{ backgroundColor: c }"
                 :class="{ selected: editingLeaveTypeData.color === c }"
                 @click="editingLeaveTypeData.color = c">
            </div>
          </div>
        </div>
        
        <div class="field add-quota-field">
          <label>เพิ่มโควต้าให้พนักงานทุกคน (ชม.)</label>
          <InputNumber v-model="editingLeaveTypeData.addQuotaDays" :min="0" :max="2920" showButtons class="w-full" suffix=" ชม." :step="0.5" />
          <small class="field-hint">{{ editingLeaveTypeData.addQuotaDays > 0 ? `= ${(editingLeaveTypeData.addQuotaDays / 8).toFixed(2)} วัน · ` : '' }}เพิ่มโควต้าให้พนักงานทุกคนในประเภทการลานี้ (0.5 ชม. = 30 นาที)</small>
        </div>
        
        <Divider />
        
        <div class="field">
          <label>โควต้ามาตรฐาน (ชม./ปี)</label>
          <InputNumber v-model="editingLeaveTypeData.default_quota_hours" :min="0" :max="2920" showButtons class="w-full" suffix=" ชม." :step="1" :disabled="!editingLeaveTypeData.overwriteQuota" />
          <small class="field-hint">{{ (editingLeaveTypeData.default_quota_hours / 8).toFixed(1) }} วัน (1 วัน = 8 ชม.) · ค่าที่พนักงานส่วนใหญ่ได้ พนักงานใหม่จะได้ค่านี้</small>
          <div class="overwrite-quota-row">
            <Checkbox v-model="editingLeaveTypeData.overwriteQuota" :binary="true" inputId="overwriteQuota" />
            <label for="overwriteQuota">ตั้งโควต้าของพนักงานทุกคนเป็นค่านี้ (ทับค่าที่ตั้งรายคน)</label>
          </div>
        </div>
        <div class="field">
          <label>ต้องลาล่วงหน้า (วัน)</label>
          <InputNumber v-model="editingLeaveTypeData.advance_days" :min="0" :max="30" showButtons class="w-full" suffix=" วัน" />
          <small class="field-hint">0 = ไม่ต้องลาล่วงหน้า, เช่น ลากิจ = 3 วัน</small>
        </div>
      </div>
      <template #footer>
        <Button label="ยกเลิก" icon="pi pi-times" @click="showEditLeaveTypeDialog = false" severity="secondary" />
        <Button label="บันทึก" icon="pi pi-check" @click="saveLeaveType" :loading="savingLeaveType" />
      </template>
    </Dialog>
    
    <!-- Edit Quota Dialog -->
    <Dialog v-model:visible="showEditQuotaDialog" header="แก้ไขโควต้าการลา" :modal="true" :draggable="false" :style="{ width: '90vw', maxWidth: '550px' }">
      <div class="edit-quota-form" v-if="editingUser">
        <div class="user-info">
          <i class="pi pi-user"></i>
          <div>
            <h4>{{ editingUser.firstname }} {{ editingUser.lastname }}{{ editingUser.nickname ? ` (${editingUser.nickname})` : '' }}</h4>
            <small>{{ editingUser.department }} - {{ editingUser.position }}</small>
          </div>
        </div>
        
        <Divider />
        
        <div class="field">
          <label>ประเภทการลา</label>
          <Badge :value="editingLeaveType?.label" :style="{ backgroundColor: $accessibleBg(editingLeaveType?.color), color: '#fff' }" />
        </div>
        
        <div class="field add-quota-field">
          <label>เพิ่มชั่วโมงลา (ชม.)</label>
          <InputNumber v-model="addQuotaHours" :min="0" :max="2920" showButtons class="w-full" suffix=" ชม." :step="0.5" @input="handleAddQuota" />
          <small class="field-hint">{{ addQuotaHours > 0 ? `= ${(addQuotaHours / 8).toFixed(2)} วัน (0.5 ชม. = 30 นาที)` : '0.5 ชม. = 30 นาที' }} เพิ่มโควต้าทั้งหมดและคงเหลือพร้อมกัน</small>
        </div>
        
        <Divider />
        
        <div class="field">
          <label>โควต้าทั้งหมด (ชม./ปี) *</label>
          <InputNumber v-model="newQuotaHours" :min="0" :max="2920" showButtons class="w-full" suffix=" ชม." :step="0.5" />
          <small class="field-hint">ปัจจุบัน: {{ fmtNum(currentQuota * 8) }} ชม. ({{ fmtNum(currentQuota) }} วัน) · แก้ช่องนี้อย่างเดียว วันที่ใช้ไปจะไม่เปลี่ยน</small>
        </div>
        
        <div class="field">
          <label>โควต้าคงเหลือ (ชม.) *</label>
          <InputNumber v-model="newRemainingHours" :min="0" :max="newQuotaHours" showButtons class="w-full" suffix=" ชม." :step="0.5" />
          <small class="field-hint">ปัจจุบัน: {{ fmtNum(currentRemaining * 8) }} ชม. ({{ fmtNum(currentRemaining) }} วัน) · ใช้ไปแล้ว {{ fmtNum(currentUsed * 8) }} ชม. ({{ fmtNum(currentUsed) }} วัน)</small>
        </div>
      </div>
      <template #footer>
        <Button label="ยกเลิก" icon="pi pi-times" @click="closeEditDialog" severity="secondary" />
        <Button label="บันทึก" icon="pi pi-check" @click="saveQuota" :loading="saving" />
      </template>
    </Dialog>

    <!-- Holiday Management Dialog -->
    <Dialog v-model:visible="showHolidayDialog" header="กำหนดวันหยุด" :modal="true" :draggable="false" :style="{ width: '95vw', maxWidth: '700px' }">
      <div class="holiday-form">
        <div class="field">
          <label>เลือกวันหยุด (คลิกวันที่ในปฏิทิน)</label>
          <Calendar v-model="calendarClickValue" :viewDate="holidayCalendarViewDate" @date-select="onHolidayDateClick" @month-change="onHolidayMonthChange" selectionMode="single" :inline="true" class="w-full holiday-calendar" dateFormat="dd/mm/yy">
            <template #date="slotProps">
              <span :class="getHolidayDateClass(slotProps.date)" class="date-cell">
                {{ slotProps.date.day }}
              </span>
            </template>
          </Calendar>
        </div>
        
        <Divider />
        
        <div class="existing-holidays">
          <h4>วันหยุดที่กำหนดไว้</h4>
          <div v-if="holidays.length === 0" class="no-holidays">ยังไม่มีวันหยุดที่กำหนด</div>
          <div v-else class="holiday-chips">
            <Chip v-for="h in holidays" :key="h.id" :label="formatHolidayDate(h.holiday_date)" removable @remove="removeHoliday(h.id)" class="holiday-chip" />
          </div>
        </div>
      </div>
      <template #footer>
        <Button label="ปิด" icon="pi pi-times" @click="closeHolidayDialog" severity="secondary" />
        <Button label="บันทึกวันหยุด" icon="pi pi-check" @click="saveHolidays" :loading="savingHolidays" :disabled="!selectedHolidayDates?.length && !pendingDeleteIds?.length" />
      </template>
    </Dialog>
  </div>
</template>

<script setup>
import { ref, onMounted, computed, watch } from 'vue'
import { useToast } from 'primevue/usetoast'
import { useConfirm } from 'primevue/useconfirm'
import axios from '@/utils/axiosConfig'
import { usePermissions } from '@/composables/usePermissions'
import EnhancedDataTable from '@/components/EnhancedDataTable.vue'
import Calendar from 'primevue/calendar'
import Chip from 'primevue/chip'
import Checkbox from 'primevue/checkbox'
import InputNumber from 'primevue/inputnumber'
import Divider from 'primevue/divider'

const toast = useToast()
const confirm = useConfirm()

// สิทธิ์รายฟีเจอร์ตั้งได้ที่หน้า "จัดการสิทธิ์" (backend ตรวจสิทธิ์เดียวกันนี้อีกชั้น — ที่นี่แค่ซ่อนปุ่มไม่ให้กดแล้วโดน 403)
const { hasAccess } = usePermissions()
const canManageHolidays = computed(() => hasAccess('/management/leave#holidays'))
const canManageLeaveTypes = computed(() => hasAccess('/management/leave#leave-types'))
const users = ref([])
const leaveTypes = ref([])
const showAddLeaveTypeDialog = ref(false)
const showEditQuotaDialog = ref(false)
const showEditLeaveTypeDialog = ref(false)
const showHolidayDialog = ref(false)
const holidays = ref([])
const selectedHolidayDates = ref([])
const pendingDeleteIds = ref([])
const calendarClickValue = ref(null)
const holidayCalendarViewDate = ref(new Date())
const savingHolidays = ref(false)
const adding = ref(false)
const saving = ref(false)
const savingLeaveType = ref(false)
const newLeaveTypeName = ref('')
const newLeaveTypeQuotaHours = ref(0)
const newLeaveTypeAdvanceDays = ref(0)

// Color options for leave types
const colorOptions = ['#ef4444', '#f59e0b', '#10b981', '#2563eb', '#8b5cf6', '#ec4899', '#06b6d4', '#84cc16']

// Edit leave type states
const editingLeaveTypeData = ref(null)

// Filter states (ช่องค้นหาข้อความอยู่ใน EnhancedDataTable)
const selectedDepartment = ref(null)
const selectedPosition = ref(null)
const departments = ref([])
const positions = ref([])

const fmtNum = (val) => parseFloat((+val).toPrecision(10))

// Edit quota states
const editingUser = ref(null)
const editingLeaveType = ref(null)
const currentQuota = ref(0)
const currentRemaining = ref(0)
const newQuotaHours = ref(0)
const newRemainingHours = ref(0)
const addQuotaHours = ref(0)
const currentUsed = ref(0)

// คงเหลือที่ควรเป็นเมื่อวันที่ใช้ไปไม่เปลี่ยน (คนที่ใช้เกินโควตาแสดง 0)
const expectedRemainingHours = (quotaHours) => Math.max(0, quotaHours - currentUsed.value * 8)
// เทียบจากค่า ไม่ดักการพิมพ์ — การวางค่าหรือคีย์บอร์ดมือถือไม่ส่งเหตุการณ์พิมพ์ของช่องตัวเลข
const remainingEdited = () => Math.abs(newRemainingHours.value - expectedRemainingHours(newQuotaHours.value)) > 0.001

// แก้โควตาทั้งหมดโดยยังไม่ได้แก้คงเหลือ: วันที่ใช้ไปคงเดิม คงเหลือจึงเปลี่ยนตาม
watch(newQuotaHours, (hours, previous) => {
  if (addQuotaHours.value > 0) return
  if (Math.abs(newRemainingHours.value - expectedRemainingHours(previous)) <= 0.001) {
    newRemainingHours.value = expectedRemainingHours(hours)
  }
})

// ค้นหาขั้นสูง: ชื่อ/แผนก/ตำแหน่ง + ตัวเลขของแต่ละประเภทการลา (เช่น "ลาพักร้อน — คงเหลือ น้อยกว่า 2")
const searchColumns = computed(() => [
  { field: 'full_name', header: 'ชื่อ-นามสกุล' },
  { field: 'nickname', header: 'ชื่อเล่น' },
  { field: 'department', header: 'แผนก' },
  { field: 'position', header: 'ตำแหน่ง' },
  ...leaveTypes.value.flatMap(type => [
    { field: `${type.value}_remaining`, header: `${type.label} — คงเหลือ (วัน)`, type: 'number' },
    { field: `${type.value}_used`, header: `${type.label} — ใช้ไป (วัน)`, type: 'number' },
    { field: `${type.value}_pending`, header: `${type.label} — รออนุมัติ (วัน)`, type: 'number' },
    { field: `${type.value}_quota`, header: `${type.label} — โควต้า (วัน)`, type: 'number' }
  ])
])

// Computed filtered users
const filteredUsers = computed(() => {
  let filtered = users.value

  // Department filter
  if (selectedDepartment.value) {
    filtered = filtered.filter(user => user.department === selectedDepartment.value)
  }

  // Position filter
  if (selectedPosition.value) {
    filtered = filtered.filter(user => user.position === selectedPosition.value)
  }

  return filtered
})

const existingHolidayTimestamps = computed(() => {
  return holidays.value.map(h => {
    const d = new Date(h.holiday_date)
    d.setHours(0, 0, 0, 0)
    return d.getTime()
  })
})

const pendingHolidayTimestamps = computed(() => {
  return selectedHolidayDates.value.map(d => {
    const date = new Date(d)
    date.setHours(0, 0, 0, 0)
    return date.getTime()
  })
})

const pendingDeleteTimestamps = computed(() => {
  return pendingDeleteIds.value.map(id => {
    const h = holidays.value.find(h => h.id === id)
    if (!h) return null
    const d = new Date(h.holiday_date)
    d.setHours(0, 0, 0, 0)
    return d.getTime()
  }).filter(Boolean)
})

const getHolidayDateClass = (dateObj) => {
  const checkDate = new Date(dateObj.year, dateObj.month, dateObj.day)
  checkDate.setHours(0, 0, 0, 0)
  const ts = checkDate.getTime()
  if (pendingDeleteTimestamps.value.includes(ts)) return 'delete-holiday-date'
  if (existingHolidayTimestamps.value.includes(ts)) return 'holiday-date'
  if (pendingHolidayTimestamps.value.includes(ts)) return 'pending-holiday-date'
  return ''
}

const onHolidayDateClick = (date) => {
  calendarClickValue.value = null
  const clicked = new Date(date)
  clicked.setHours(0, 0, 0, 0)
  const ts = clicked.getTime()

  // คลิกวันที่ mark ลบอยู่แล้ว → ยกเลิก mark
  if (pendingDeleteTimestamps.value.includes(ts)) {
    const h = holidays.value.find(h => {
      const d = new Date(h.holiday_date)
      d.setHours(0, 0, 0, 0)
      return d.getTime() === ts
    })
    if (h) pendingDeleteIds.value = pendingDeleteIds.value.filter(id => id !== h.id)
    return
  }

  // คลิกวันหยุดที่บันทึกแล้ว → mark ลบ
  const savedIdx = existingHolidayTimestamps.value.indexOf(ts)
  if (savedIdx >= 0) {
    pendingDeleteIds.value.push(holidays.value[savedIdx].id)
    return
  }

  // toggle pending add
  const pendingIdx = pendingHolidayTimestamps.value.indexOf(ts)
  if (pendingIdx >= 0) {
    selectedHolidayDates.value.splice(pendingIdx, 1)
  } else {
    selectedHolidayDates.value.push(new Date(clicked))
  }
}

const onHolidayMonthChange = ({ month, year }) => {
  holidayCalendarViewDate.value = new Date(year, month - 1, 1)
}

const closeHolidayDialog = () => {
  showHolidayDialog.value = false
  selectedHolidayDates.value = []
  pendingDeleteIds.value = []
}

onMounted(() => {
  loadLeaveTypes()
  loadUsers()
  loadHolidays()
})

const loadHolidays = async () => {
  try {
    const response = await axios.get('/api/leave/holidays')
    holidays.value = response.data
  } catch { /* ignore */ }
}

const formatHolidayDate = (date) => {
  return new Date(date).toLocaleDateString('th-TH', { day: 'numeric', month: 'short', year: 'numeric' })
}

const saveHolidays = async () => {
  if (!selectedHolidayDates.value?.length && !pendingDeleteIds.value?.length) return
  savingHolidays.value = true
  try {
    if (pendingDeleteIds.value.length) {
      await Promise.all(pendingDeleteIds.value.map(id => axios.delete(`/api/leave/holidays/${id}`)))
      pendingDeleteIds.value = []
    }
    if (selectedHolidayDates.value.length) {
      const dates = selectedHolidayDates.value.map(d => {
        const date = new Date(d)
        const y = date.getFullYear()
        const m = String(date.getMonth() + 1).padStart(2, '0')
        const day = String(date.getDate()).padStart(2, '0')
        return `${y}-${m}-${day}`
      })
      await axios.post('/api/leave/holidays', { dates })
      selectedHolidayDates.value = []
    }
    toast.add({ severity: 'success', summary: 'สำเร็จ', detail: 'บันทึกวันหยุดเรียบร้อย', life: 3000 })
    await loadHolidays()
  } catch (err) {
    toast.add({ severity: 'error', summary: 'เกิดข้อผิดพลาด', detail: err.response?.data?.error || 'ไม่สามารถบันทึกได้', life: 3000 })
  } finally {
    savingHolidays.value = false
  }
}

const removeHoliday = async (id) => {
  try {
    await axios.delete(`/api/leave/holidays/${id}`)
    toast.add({ severity: 'success', summary: 'สำเร็จ', detail: 'ลบวันหยุดเรียบร้อย', life: 3000 })
    await loadHolidays()
  } catch { /* ignore */ }
}

const loadLeaveTypes = async () => {
  try {
    const response = await axios.get('/api/leave/leave-types')
    leaveTypes.value = response.data
  } catch { // ignore
    
  }
}

const loadUsers = async () => {
  try {
    const usersRes = await axios.get('/api/users')
    
    // ชื่อเต็มใช้เรียง/ค้นหา (เดิมเรียงด้วยชื่อต้นอย่างเดียว)
    const withName = (user) => ({ ...user, full_name: `${user.firstname || ''} ${user.lastname || ''}`.trim() })
    users.value = await Promise.all(usersRes.data.map(async (user) => {
      try {
        const quotaRes = await axios.get(`/api/leave/quota/${user.id}`)
        const quotaData = quotaRes.data
        
        const userData = withName(user)
        
        // Add quota data for each leave type dynamically
        for (const [leaveType, data] of Object.entries(quotaData)) {
          userData[`${leaveType}_quota`] = data?.quota || 0
          userData[`${leaveType}_used`] = data?.usedDays || 0
          userData[`${leaveType}_remaining`] = data?.remainingDays || 0
          // ใบที่ยื่นแล้วแต่ยังไม่อนุมัติ — กันโควตาไว้แล้ว พนักงานยื่นเกิน "คงเหลือ − รออนุมัติ" ไม่ได้
          userData[`${leaveType}_pending`] = data?.pendingDays || 0
        }
        
        return userData
      } catch { // ignore
        // โหลดไม่สำเร็จ: ห้ามแก้แถวนี้ — ค่าบนหน้าจอเป็น 0 ไม่ใช่ค่าจริง ถ้าแก้จะทับวันที่ใช้ไปของพนักงาน
        return { ...withName(user), quotaLoadFailed: true }
      }
    }))
    
    // Extract unique departments and positions
    extractFilters()
  } catch { // ignore
    toast.add({
      severity: 'error',
      summary: 'เกิดข้อผิดพลาด',
      detail: 'ไม่สามารถโหลดข้อมูลได้',
      life: 3000
    })
  }
}

const extractFilters = () => {
  // Extract unique departments
  const depts = [...new Set(users.value.map(u => u.department).filter(Boolean))].sort((a, b) => a.localeCompare(b, 'th'))
  departments.value = depts.map(d => ({ label: d, value: d }))
  
  // Extract unique positions
  const pos = [...new Set(users.value.map(u => u.position).filter(Boolean))].sort((a, b) => a.localeCompare(b, 'th'))
  positions.value = pos.map(p => ({ label: p, value: p }))
}

const editQuota = (user, leaveType) => {
  if (user.quotaLoadFailed) {
    toast.add({ severity: 'warn', summary: 'ยังแก้ไม่ได้', detail: 'โหลดโควต้าของพนักงานคนนี้ไม่สำเร็จ กรุณารีเฟรชหน้าแล้วลองใหม่', life: 5000 })
    return
  }
  editingUser.value = user
  editingLeaveType.value = leaveType
  currentQuota.value = user[`${leaveType.value}_quota`] || 0
  currentRemaining.value = user[`${leaveType.value}_remaining`] || 0
  currentUsed.value = user[`${leaveType.value}_used`] || 0
  newQuotaHours.value = currentQuota.value * 8
  newRemainingHours.value = currentRemaining.value * 8
  addQuotaHours.value = 0
  showEditQuotaDialog.value = true
}

const handleAddQuota = () => {
  if (addQuotaHours.value > 0) {
    newQuotaHours.value = (currentQuota.value * 8) + addQuotaHours.value
    newRemainingHours.value = (currentRemaining.value * 8) + addQuotaHours.value
  } else {
    newQuotaHours.value = currentQuota.value * 8
    newRemainingHours.value = currentRemaining.value * 8
  }
}

const closeEditDialog = () => {
  showEditQuotaDialog.value = false
  editingUser.value = null
  editingLeaveType.value = null
  currentQuota.value = 0
  currentRemaining.value = 0
  currentUsed.value = 0
  newQuotaHours.value = 0
  newRemainingHours.value = 0
  addQuotaHours.value = 0
}

const saveQuota = async () => {
  const newQuota = newQuotaHours.value / 8
  const newRemaining = newRemainingHours.value / 8
  
  const editedRemaining = remainingEdited()
  if (newQuota === currentQuota.value && !editedRemaining && addQuotaHours.value === 0) {
    toast.add({
      severity: 'info',
      summary: 'ไม่มีการเปลี่ยนแปลง',
      detail: 'โควต้าไม่ได้เปลี่ยนแปลง',
      life: 3000
    })
    return
  }

  if (editedRemaining && newRemainingHours.value > newQuotaHours.value) {
    toast.add({
      severity: 'error',
      summary: 'ข้อผิดพลาด',
      detail: 'โควต้าคงเหลือต้องไม่เกินโควต้าทั้งหมด',
      life: 3000
    })
    return
  }

  saving.value = true
  try {
    // ส่ง remaining เฉพาะเมื่อ HR ตั้งใจแก้คงเหลือ / expected_used กันบันทึกทับเมื่อหน้าจอเก่ากว่าข้อมูลจริง
    const payload = addQuotaHours.value > 0
      ? { addQuota: addQuotaHours.value / 8, expected_used: currentUsed.value }
      : { quota: newQuota, ...(editedRemaining ? { remaining: newRemaining } : {}), expected_used: currentUsed.value }

    await axios.put(`/api/leave/quota/${editingUser.value.id}/${encodeURIComponent(editingLeaveType.value.value)}`, payload)

    toast.add({
      severity: 'success',
      summary: 'สำเร็จ',
      detail: 'แก้ไขโควต้าเรียบร้อยแล้ว',
      life: 3000
    })

    closeEditDialog()
    await loadUsers()
  } catch (err) {
    toast.add({
      severity: 'error',
      summary: 'เกิดข้อผิดพลาด',
      detail: err.response?.data?.error || 'ไม่สามารถแก้ไขโควต้าได้',
      life: 5000
    })
    if (err.response?.status === 409) {
      closeEditDialog()
      await loadUsers()
    }
  } finally {
    saving.value = false
  }
}

const closeAddDialog = () => {
  showAddLeaveTypeDialog.value = false
  newLeaveTypeName.value = ''
  newLeaveTypeQuotaHours.value = 0
  newLeaveTypeAdvanceDays.value = 0
}

const addLeaveType = async () => {
  if (!newLeaveTypeName.value.trim()) {
    toast.add({
      severity: 'error',
      summary: 'ข้อผิดพลาด',
      detail: 'กรุณากรอกชื่อประเภทการลา',
      life: 3000
    })
    return
  }

  adding.value = true
  try {
    await axios.post('/api/leave/leave-types', {
      name: newLeaveTypeName.value.trim(),
      default_quota: newLeaveTypeQuotaHours.value / 8,
      advance_days: newLeaveTypeAdvanceDays.value
    })

    toast.add({
      severity: 'success',
      summary: 'สำเร็จ',
      detail: 'เพิ่มประเภทการลาใหม่เรียบร้อยแล้ว',
      life: 3000
    })

    closeAddDialog()
    await loadLeaveTypes()
    await loadUsers()
  } catch (err) {
    toast.add({
      severity: 'error',
      summary: 'เกิดข้อผิดพลาด',
      detail: err.response?.data?.error || 'ไม่สามารถเพิ่มประเภทการลาได้',
      life: 3000
    })
  } finally {
    adding.value = false
  }
}

const confirmDeleteLeaveType = (type) => {
  confirm.require({
    message: `ต้องการลบประเภทการลา "${type.label}" ใช่หรือไม่?\n\nข้อมูลโควต้าของพนักงานทุกคนจะถูกลบด้วย`,
    header: 'ยืนยันการลบ',
    icon: 'pi pi-exclamation-triangle',
    acceptLabel: 'ลบ',
    rejectLabel: 'ยกเลิก',
    acceptClass: 'p-button-danger',
    accept: () => {
      deleteLeaveType(type.value)
    }
  })
}

const deleteLeaveType = async (leaveType) => {
  try {
    await axios.delete(`/api/leave/leave-types/${encodeURIComponent(leaveType)}`)

    toast.add({
      severity: 'success',
      summary: 'สำเร็จ',
      detail: 'ลบประเภทการลาเรียบร้อยแล้ว',
      life: 3000
    })

    await loadLeaveTypes()
    await loadUsers()
  } catch (err) {
    toast.add({
      severity: 'error',
      summary: 'เกิดข้อผิดพลาด',
      detail: err.response?.data?.error || 'ไม่สามารถลบประเภทการลาได้',
      life: 3000
    })
  }
}

const editLeaveType = (type) => {
  editingLeaveTypeData.value = { 
    ...type,
    default_quota_hours: (type.default_quota || 0) * 8,
    addQuotaDays: 0,
    overwriteQuota: false
  }
  showEditLeaveTypeDialog.value = true
}

const saveLeaveType = () => {
  const data = editingLeaveTypeData.value
  if (!data) return
  if (!data.overwriteQuota) {
    submitLeaveType()
    return
  }
  confirm.require({
    message: `ตั้งโควต้า "${data.label}" ของพนักงานทุกคนเป็น ${(data.default_quota_hours / 8).toFixed(2)} วัน ใช่หรือไม่?\n\nค่าที่ตั้งรายคนไว้จะถูกทับ ส่วนวันที่ใช้ไปไม่เปลี่ยน`,
    header: 'ยืนยันทับโควต้าทุกคน',
    icon: 'pi pi-exclamation-triangle',
    acceptLabel: 'ทับโควต้าทุกคน',
    rejectLabel: 'ยกเลิก',
    acceptClass: 'p-button-danger',
    accept: submitLeaveType
  })
}

const submitLeaveType = async () => {
  const data = editingLeaveTypeData.value
  if (!data) return

  savingLeaveType.value = true
  try {
    await axios.put(`/api/leave/leave-types/${encodeURIComponent(data.value)}`, {
      display_name: data.label,
      color: data.color,
      advance_days: data.advance_days,
      addQuota: (data.addQuotaDays || 0) / 8,
      ...(data.overwriteQuota ? { overwrite_quota: true, default_quota: data.default_quota_hours / 8 } : {})
    })

    toast.add({
      severity: 'success',
      summary: 'สำเร็จ',
      detail: 'แก้ไขประเภทการลาเรียบร้อยแล้ว',
      life: 3000
    })

    showEditLeaveTypeDialog.value = false
    editingLeaveTypeData.value = null
    await loadLeaveTypes()
    await loadUsers()
  } catch (err) {
    toast.add({
      severity: 'error',
      summary: 'เกิดข้อผิดพลาด',
      detail: err.response?.data?.error || 'ไม่สามารถแก้ไขประเภทการลาได้',
      life: 3000
    })
  } finally {
    savingLeaveType.value = false
  }
}
</script>

<style scoped>
.leave-management-container {
  padding: 0.6rem 1rem;
  padding-bottom: 0;
  max-width: 100%;
  margin: 0 auto;
  
  background: transparent; /* พื้นหลังหน้ามาจาก body (theme.css) */
  height: 100%;
  overflow: auto;
}

.header-card {
  background: var(--brand-gradient);
  color: white;
  border: none;
  box-shadow: none;
}

.header-card :deep(.p-card-body) {
  padding: 1.5rem;
}

.header-card :deep(.p-card-content) {
  padding: 0;
}

.header-content {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.back-btn {
  color: white !important;
}

.header-title {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.header-title i {
  font-size: 1.5rem;
}

.header-title h1 {
  margin: 0;
  font-size: 1.5rem;
  font-weight: 600;
}

.table-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.table-header h3 {
  margin: 0;
  color: #2c3e50;
}

.filter-dropdown {
  width: 14rem;
  max-width: 100%;
}

.table-wrapper {
  overflow: auto;
  max-width: 100%;
}

.table-wrapper :deep(.p-datatable-wrapper) {
  overflow: auto;
}

.table-wrapper :deep(.p-datatable-scrollable .p-datatable-wrapper) {
  overflow: auto;
}

.leave-type-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
}

.leave-type-header :deep(.p-badge) {
  white-space: nowrap;
  overflow: visible;
}

.leave-type-actions {
  display: flex;
  gap: 0;
}

/* ปุ่มแก้/ลบบนหัวคอลัมน์ (พื้นน้ำเงิน): สีฟ้า/แดงเดิมกลืนกับพื้น (contrast ~1.3:1) — ใช้สีขาว */
.leave-type-actions .p-button.p-button-text {
  color: #fff;
}

.leave-type-actions .p-button.p-button-text:hover {
  background: rgba(255, 255, 255, 0.2);
}

.advance-days-hint {
  display: block;
  font-size: max(0.75rem, var(--min-fs));
  color: #525f70;
  margin-top: 0.25rem;
}

.color-picker-row {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.color-option {
  width: 32px;
  height: 32px;
  border-radius: 6px;
  cursor: pointer;
  border: 2px solid transparent;
  transition: all 0.2s;
}

.color-option.selected {
  border-color: #2c3e50;
  outline: 2px solid #2c3e50;
  outline-offset: 2px;
}

.quota-cell {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.quota-row {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.quota-row small {
  font-size: max(0.85rem, var(--min-fs));
  color: #525f70;
  min-width: 60px;
}

.quota-value {
  font-weight: 600;
  color: #2c3e50;
  font-size: 0.9rem;
  /* "30 วัน (240 ชม.)" ไม่ตัดบรรทัด — คอลัมน์แคบบนมือถือถูกบีบเหลือ ~40px เป็น 3 บรรทัด; ตารางเลื่อนแนวนอนอยู่แล้วจึงให้คอลัมน์ขยายแทน */
  white-space: nowrap;
}

.remaining {
  font-size: max(0.85rem, var(--min-fs));
  color: #525f70;
  padding-left: 60px;
}

/* วันที่ยื่นแล้วแต่ยังไม่อนุมัติ (กันโควตาไว้แล้ว) — สีน้ำตาลเข้ม contrast ≥ 4.5:1 บนพื้นขาว/แถวสลับสี */
.quota-cell .pending-quota {
  font-size: max(0.8rem, var(--min-fs));
  color: #92400e;
  padding-left: 60px;
}

.edit-quota-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  padding: 1rem 0;
}

.edit-quota-form .field {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.edit-quota-form label {
  font-weight: 600;
  color: #2c3e50;
}

.field-hint {
  color: #525f70;
  font-size: max(0.85rem, var(--min-fs));
  margin-top: 0.25rem;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  background: #f8f9fa;
  border-radius: 8px;
}

.user-info i {
  font-size: 2rem;
  color: #1d4ed8;
}

.user-info h4 {
  margin: 0;
  color: #2c3e50;
  font-size: 1.1rem;
}

.user-info small {
  color: #525f70;
}

.leave-type-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  padding: 1rem 0;
}

.leave-type-form .field {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.leave-type-form label {
  font-weight: 600;
  color: #2c3e50;
}

.leave-type-form small {
  color: #525f70;
  font-size: max(0.8rem, var(--min-fs));
}

.quota-cell {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.quota-cell small {
  font-size: max(0.85rem, var(--min-fs));
  color: #525f70;
}

.header-actions {
  display: flex;
  gap: 0.5rem;
}

.overwrite-quota-row {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-top: 0.5rem;
}

.overwrite-quota-row label {
  margin: 0;
  font-weight: 500;
}

.add-quota-field {
  background: #f0fdf4;
  padding: 1rem;
  border-radius: 8px;
  border: 2px solid #86efac;
}

.add-quota-field label {
  color: #166534 !important;
  font-weight: 700 !important;
}

.add-quota-field .field-hint {
  color: #15803d;
  font-weight: 500;
}

.holiday-form .field {
  margin-bottom: 1rem;
}

.holiday-form label {
  display: block;
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.holiday-calendar {
  width: 100%;
}

.holiday-calendar :deep(.p-datepicker-calendar td) {
  padding: 0.25rem;
}

.date-cell {
  display: flex;
  width: 2.5rem;
  height: 2.5rem;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
}

.holiday-date {
  background-color: #d73d3d !important;
  color: #fff !important;
  font-weight: 600;
}

.pending-holiday-date {
  background-color: #2563eb !important;
  color: #fff !important;
  font-weight: 600;
}

.delete-holiday-date {
  background-color: #727780 !important;
  color: #fff !important;
  font-weight: 600;
  text-decoration: line-through;
}

.existing-holidays h4 {
  margin: 0 0 0.75rem 0;
  color: #2c3e50;
}

.no-holidays {
  color: #525f70;
  font-style: italic;
}

.holiday-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.holiday-chip {
  background: #d73d3d !important;
  color: white !important;
}

@media (max-width: 768px) {
  .leave-management-container {
    padding: 0.5rem;
  }

  .table-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
  }

  .table-header button {
    width: 100%;
  }
  
  .header-actions {
    flex-direction: column;
    width: 100%;
  }
  
  .header-actions button {
    width: 100%;
  }
  
  .filter-dropdown {
    width: 100%;
  }
}
</style>
