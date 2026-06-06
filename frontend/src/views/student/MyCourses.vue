<template>
  <div>
    <h2>我的课程</h2>

    <div class="group-section">
      <h3 class="group-title">进行中课程</h3>
      <el-table :data="activeCourses" v-loading="loading" style="margin-top: 15px" empty-text="暂无进行中的课程">
        <el-table-column prop="code" label="课程代码" />
        <el-table-column prop="name" label="课程名称" />
        <el-table-column prop="credit" label="学分" />
        <el-table-column prop="teacher_name" label="授课教师" />
        <el-table-column prop="schedule_day" label="星期" />
        <el-table-column prop="schedule_time" label="时间" />
        <el-table-column prop="location" label="教室" />
        <el-table-column label="成绩状态" width="100">
          <template #default="scope">
            <el-tag :type="scope.row.grade_status === '已录入' ? 'success' : 'info'">
              {{ scope.row.grade_status }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column label="状态">
          <template #default="scope">
            <el-tag :type="scope.row.status === 'enrolled' ? 'success' : 'warning'">
              {{ scope.row.status === 'enrolled' ? '已选' : '已完成' }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column label="操作" width="120">
          <template #default="scope">
            <el-button v-if="scope.row.status === 'enrolled'" size="small" type="danger" @click="dropCourse(scope.row.course_id)">退课</el-button>
          </template>
        </el-table-column>
      </el-table>
    </div>

    <div class="group-section" v-if="droppedCourses.length > 0">
      <h3 class="group-title">已退课</h3>
      <el-table :data="droppedCourses" v-loading="loading" style="margin-top: 15px">
        <el-table-column prop="code" label="课程代码" />
        <el-table-column prop="name" label="课程名称" />
        <el-table-column prop="credit" label="学分" />
        <el-table-column prop="teacher_name" label="授课教师" />
        <el-table-column label="退课时间">
          <template #default="scope">
            {{ formatDateTime(scope.row.dropped_at) }}
          </template>
        </el-table-column>
        <el-table-column label="成绩状态" width="100">
          <template #default="scope">
            <el-tag :type="scope.row.grade_status === '已录入' ? 'success' : 'info'">
              {{ scope.row.grade_status }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column label="状态">
          <template #default="scope">
            <el-tag type="danger">已退课</el-tag>
          </template>
        </el-table-column>
      </el-table>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import request from '../../api/request'
import { ElMessage, ElMessageBox } from 'element-plus'

const courses = ref([])
const loading = ref(false)

const activeCourses = computed(() => {
  return courses.value.filter(c => c.status !== 'dropped')
})

const droppedCourses = computed(() => {
  return courses.value.filter(c => c.status === 'dropped')
})

const formatDateTime = (dt) => {
  if (!dt) return ''
  const d = new Date(dt)
  const y = d.getFullYear()
  const m = String(d.getMonth() + 1).padStart(2, '0')
  const day = String(d.getDate()).padStart(2, '0')
  const h = String(d.getHours()).padStart(2, '0')
  const min = String(d.getMinutes()).padStart(2, '0')
  return `${y}-${m}-${day} ${h}:${min}`
}

const dropCourse = async (id) => {
  await ElMessageBox.confirm('确定退选该课程吗？', '提示', { type: 'warning' })
  await request.post(`/enrollments/drop/${id}`)
  ElMessage.success('退课成功')
  loadData()
}

const loadData = async () => {
  loading.value = true
  courses.value = await request.get('/enrollments/my')
  loading.value = false
}

onMounted(loadData)
</script>

<style scoped>
.group-section {
  margin-bottom: 30px;
}
.group-title {
  margin-top: 20px;
  margin-bottom: 0;
  padding-left: 10px;
  border-left: 4px solid #409eff;
  font-size: 16px;
  color: #303133;
}
</style>
