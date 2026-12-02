<template>
  <Dialog :visible="visible" modal header="ข้อมูลผู้ใช้" :style="{ width: '95vw', maxWidth: '860px' }" position="center" :draggable="false" @update:visible="$emit('update:visible', $event)">
    <div v-if="loading" class="loading-state">
      <i class="pi pi-spin pi-spinner" style="font-size: 2rem"></i>
      <p>กำลังโหลดข้อมูล...</p>
    </div>

    <div v-else-if="user" class="user-info-content">
      <div class="user-header">
        <div class="user-avatar">
          <i class="pi pi-user"></i>
        </div>
        <div class="user-title">
          <h3>{{ user.firstname }} {{ user.lastname }}{{ user.nickname ? ` (${user.nickname})` : '' }}</h3>
          <span class="role-badge" :style="getRoleStyle(user.role)">{{ getRoleLabel(user.role) }}</span>
        </div>
      </div>

      <div class="user-details">
        <div class="detail-row">
          <span class="detail-label"><i class="pi pi-id-card"></i> รหัสพนักงาน</span>
          <span class="detail-value">{{ user.employee_id || '-' }}</span>
        </div>

        <div class="detail-row">
          <span class="detail-label"><i class="pi pi-envelope"></i> Email</span>
          <span class="detail-value">{{ user.email || '-' }}</span>
        </div>

        <div class="detail-row">
          <span class="detail-label"><i class="pi pi-phone"></i> เบอร์โทร</span>
          <span class="detail-value">{{ user.phone || '-' }}</span>
        </div>

        <div class="detail-row">
          <span class="detail-label"><i class="pi pi-briefcase"></i> ตำแหน่ง</span>
          <span class="detail-value">{{ user.position || '-' }}</span>
        </div>

        <div class="detail-row">
          <span class="detail-label"><i class="pi pi-building"></i> แผนก</span>
          <span class="detail-value">{{ user.department || '-' }}</span>
        </div>

        <div class="detail-row">
          <span class="detail-label"><i class="pi pi-circle-fill"></i> สถานะ</span>
          <Badge :value="user.is_active ? 'ใช้งาน' : 'ปิดใช้งาน'" :severity="user.is_active ? 'success' : 'danger'" />
        </div>
      </div>

      <!-- ปฏิทินส่วนตัว: วันที่ลงงาน (รวมที่ลงล่วงหน้า), วันลา และวันหยุดชุดเดียวกับปฏิทินแจ้งลา -->
      <section class="schedule-section" aria-labelledby="user-schedule-title">
        <h4 id="user-schedule-title"><i class="pi pi-calendar"></i> ปฏิทินงานและวันลา</h4>
        <UserScheduleCalendar :userId="user.id" :userLabel="`${user.firstname || ''} ${user.lastname || ''}`.trim()" />
      </section>
    </div>

    <div v-else class="error-state">
      <i class="pi pi-exclamation-triangle" style="font-size: 2rem; color: #b45309"></i>
      <p>ไม่พบข้อมูลผู้ใช้</p>
    </div>
  </Dialog>
</template>

<script>
import axios from '@/utils/axiosConfig'
import UserScheduleCalendar from '@/components/UserScheduleCalendar.vue'

export default {
  name: 'UserInfoDialog',
  components: { UserScheduleCalendar },
  props: {
    visible: Boolean,
    userName: String,
    userId: Number
  },
  emits: ['update:visible'],
  mounted() {
    if (this.visible && (this.userId || this.userName)) {
      this.loadUserInfo()
    }
  },
  data() {
    return {
      user: null,
      loading: false
    }
  },
  watch: {
    visible(newVal) {
      if (newVal) {
        this.loadUserInfo()
      }
    }
  },
  methods: {
    async loadUserInfo() {
      if (!this.userName && !this.userId) return

      this.loading = true
      this.user = null

      try {
        const response = await axios.get('/api/users')
        
        if (this.userId) {
          this.user = response.data.find(u => u.id === this.userId)
        } else {
          const fullName = this.userName.trim()
          this.user = response.data.find(u => {
            const userName = `${u.firstname} ${u.lastname}`.trim()
            return userName === fullName
          })
        }
      } catch {
        // ignore
      } finally {
        this.loading = false
      }
    },
    getRoleLabel(role) {
      return role || '-'
    },
    getRoleStyle(role) {
      const colors = [
        { bg: '#fee2e2', text: '#991b1b' },
        { bg: '#fef3c7', text: '#92400e' },
        { bg: '#dbeafe', text: '#1e40af' },
        { bg: '#dcfce7', text: '#166534' },
        { bg: '#f3e8ff', text: '#6b21a8' },
        { bg: '#ffedd5', text: '#9a3412' },
        { bg: '#cffafe', text: '#155e75' },
        { bg: '#fce7f3', text: '#9d174d' },
        { bg: '#e0e7ff', text: '#3730a3' },
        { bg: '#d1fae5', text: '#065f46' }
      ]
      const key = (role || '').toLowerCase()
      let hash = 0
      for (let i = 0; i < key.length; i++) hash = (hash * 31 + key.charCodeAt(i)) % colors.length
      const c = colors[hash]
      return { backgroundColor: c.bg, color: c.text }
    }
  }
}
</script>

<style scoped>
.loading-state,
.error-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 1.5rem;
  gap: 0.75rem;
  color: #525f70;
}

.user-info-content {
  padding: 0.5rem 0;
}

.user-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid #e9ecef;
}

.user-avatar {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  background-color: #2563eb;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-size: 1.8rem;
}

.user-title h3 {
  margin: 0 0 0.4rem 0;
  font-size: 1.2rem;
  color: #2c3e50;
}

/* หน้าต่างกว้างขึ้นเพื่อปฏิทิน — ข้อมูลผู้ใช้เรียง 2 คอลัมน์ ไม่ให้หน้าต่างสูงเกิน */
.user-details {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 0.5rem 0.75rem;
}

.detail-value {
  min-width: 0;
  overflow-wrap: anywhere;
  text-align: right;
}

.schedule-section {
  margin-top: 1.1rem;
  padding-top: 0.9rem;
  border-top: 1px solid #e9ecef;
}

.schedule-section h4 {
  margin: 0 0 0.6rem;
  font-size: 1rem;
  color: #1e293b;
  display: flex;
  align-items: center;
  gap: 0.4rem;
}

.detail-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem 0.75rem;
  background: #f8f9fa;
  border-radius: 6px;
}

.detail-label {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-weight: 600;
  color: #495057;
  font-size: 0.9rem;
}

.detail-label i {
  color: #525f70;
  font-size: max(0.85rem, var(--min-fs));
}

.detail-value {
  color: #2c3e50;
  font-weight: 500;
  font-size: 0.9rem;
}

@media (max-width: 768px) {
  .user-avatar {
    width: 50px;
    height: 50px;
    font-size: 1.5rem;
  }

  .user-title h3 {
    font-size: 1rem;
  }

  .user-details {
    grid-template-columns: minmax(0, 1fr);
  }

  .detail-row {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.25rem;
  }

  .detail-value {
    text-align: left;
  }

  .detail-label,
  .detail-value {
    font-size: max(0.85rem, var(--min-fs));
  }
}
.role-badge {
  display: inline-block;
  padding: 0.2rem 0.65rem;
  border-radius: 999px;
  font-size: max(0.78rem, var(--min-fs));
  font-weight: 600;
  letter-spacing: 0.02em;
}
</style>
