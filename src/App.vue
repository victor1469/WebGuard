<script setup>
import { computed, onMounted, ref } from 'vue'

const API_BASE = 'https://webguard-api.nanjiang958.workers.dev'

const activeNav = ref('总览')
const alertFilter = ref('all')
const showAddModal = ref(false)
const showAddApiModal = ref(false)
const showAddSslModal = ref(false)
const showHistoryModal = ref(false)
const showWorkspaceModal = ref(false)

const newUrl = ref('')
const newName = ref('')
const newWsName = ref('')
const newWsKey = ref('')
const newWsSlug = ref('')

// API 监测表单
const apiName = ref('')
const apiUrl = ref('')
const apiMethod = ref('GET')
const apiExpectedStatus = ref(200)
const apiKeyword = ref('')

// SSL 证书监测表单
const sslName = ref('')
const sslDomain = ref('')

const demoPresets = [
  { name: 'Cloudflare 官网', url: 'https://www.cloudflare.com' },
  { name: 'GitHub', url: 'https://github.com' },
  { name: 'Bing 必应', url: 'https://www.bing.com' }
]

const useCases = [
  {
    role: '个人站长 / 创作者',
    pain: '博客、作品集或链接卡片突然打不开，访客反馈了才知道。',
    solution: '5 分钟自动巡检 + 宕机/恢复邮件提醒，省心盯站。'
  },
  {
    role: '副业店主 / 活动策划',
    pain: '推广期或活动页访问卡顿、报错，直接影响转化与口碑。',
    solution: '独立工作区 + 公开状态页链接，异常早知道、状态可对外展示。'
  },
  {
    role: '非技术运营 / 比赛演示',
    pain: '看不懂超时或状态码含义，复盘和汇报要手动整理数据。',
    solution: '智能报错通俗解读 + 一键生成健康简报，减少排查与整理烦恼。'
  }
]

const notice = ref('')
const loading = ref(false)
const monitors = ref([])
const apiMonitors = ref([])
const sslMonitors = ref([])
const alerts = ref([])
const historyRecords = ref([])
const selectedMonitor = ref(null)
const busyIds = ref([])

const workspaces = ref([
  { id: 'default', name: '默认工作区', publicSlug: 'default', requiresKey: false }
])
const currentWorkspaceId = ref(localStorage.getItem('wg_workspace_id') || 'default')
const workspaceKeys = ref(
  JSON.parse(localStorage.getItem('wg_workspace_keys') || '{}')
)

const publicSlugParam = ref(
  new URLSearchParams(window.location.search).get('status') || ''
)
const isPublicView = computed(() => Boolean(publicSlugParam.value))
const publicData = ref(null)
const publicError = ref('')

const currentWorkspace = computed(
  () =>
    workspaces.value.find(w => w.id === currentWorkspaceId.value) ||
    workspaces.value[0] ||
    { id: 'default', name: '默认工作区', publicSlug: 'default', requiresKey: false }
)

const publicShareUrl = computed(() => {
  const slug = currentWorkspace.value?.publicSlug || 'default'
  return `${window.location.origin}/?status=${encodeURIComponent(slug)}`
})

const navItems = [
  { name: '总览', icon: '▦' },
  { name: '网站监测', icon: '◎' },
  { name: 'API 监测', icon: '⌘' },
  { name: 'SSL 证书', icon: '◇' },
  { name: '异常记录', icon: '◷' },
  { name: '系统设置', icon: '⚙' }
]

const onlineCount = computed(
  () => monitors.value.filter(item => item.status === '正常').length
)

const openIncidentCount = computed(
  () => alerts.value.filter(a => a.eventType === 'down' && !a.resolvedAt).length
)

const filteredAlerts = computed(() => {
  if (alertFilter.value === 'down') {
    return alerts.value.filter(a => a.eventType === 'down')
  }
  if (alertFilter.value === 'recovery') {
    return alerts.value.filter(a => a.eventType === 'recovery')
  }
  return alerts.value
})

const averageLatency = computed(() => {
  const values = monitors.value
    .map(item => Number(item.latencyMs))
    .filter(value => Number.isFinite(value) && value >= 0)

  if (!values.length) return '--'
  return Math.round(values.reduce((a, b) => a + b, 0) / values.length)
})

const slowestMonitor = computed(() => {
  const withLatency = monitors.
