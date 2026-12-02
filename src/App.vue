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
  const withLatency = monitors.value.filter(
    item => typeof item.latencyMs === 'number' && Number.isFinite(item.latencyMs)
  )
  if (!withLatency.length) return null
  return [...withLatency].sort((a, b) => b.latencyMs - a.latencyMs)[0]
})

const smartAdviceSummary = computed(() => {
  if (!monitors.value.length) {
    return '当前工作区还没有监测目标。建议先添加 1~3 个常用网址，开启自动巡检。'
  }
  if (openIncidentCount.value > 0) {
    return `检测到 ${openIncidentCount.value} 个尚未恢复的异常事件。建议优先查看“异常记录”中的通俗诊断建议，确认目标站点是否可正常访问。`
  }
  if (slowestMonitor.value && slowestMonitor.value.latencyMs > 2000) {
    return `整体状态平稳，但「${slowestMonitor.value.name}」响应延迟偏高（${slowestMonitor.value.latencyMs} ms），建议留意是否存在高峰期卡顿或网络绕行。`
  }
  return `当前工作区 ${monitors.value.length} 个目标运行平稳，平均响应 ${averageLatency.value}${averageLatency.value === '--' ? '' : ' ms'}，无需人工盯屏。`
})

const smartReportText = computed(() => {
  const total = monitors.value.length
  const ok = onlineCount.value
  const rate = total > 0 ? `${((ok / total) * 100).toFixed(1)}%` : '--'
  const slowestText = slowestMonitor.value
    ? `${slowestMonitor.value.name}（${slowestMonitor.value.latencyMs} ms）`
    : '无'

  return [
    `【WebGuard 健康简报 · ${currentWorkspace.value.name}】`,
    `• 监测站点：正常 ${ok} / 总计 ${total}（可用率 ${rate}）`,
    `• 平均延迟：${averageLatency.value}${averageLatency.value === '--' ? '' : ' ms'}｜最慢站点：${slowestText}`,
    `• 未恢复异常：${openIncidentCount.value} 条`,
    `• 智能建议：${smartAdviceSummary.value}`,
    `• 公开状态页：${publicShareUrl.value}`
  ].join('\n')
})

const events = computed(() => {
  if (alerts.value.length) {
    return alerts.value.slice(0, 5).map(item => ({
      type: item.eventType === 'recovery' ? 'success' : 'warning',
      title: item.eventType === 'recovery' ? '服务已恢复正常' : '检测到服务异常',
      detail: item.message || `${item.monitorName} · ${item.monitorUrl}`,
      time: formatTime(item.createdAt)
    }))
  }

  return [...monitors.value]
    .filter(item => item.lastCheckedAt)
    .sort((a, b) => new Date(b.lastCheckedAt) - new Date(a.lastCheckedAt))
    .slice(0, 5)
    .map(item => ({
      type: item.status === '正常' ? 'success' : 'warning',
      title: item.status === '正常' ? '网站检测正常' : '网站检测异常',
      detail: `${item.name} · ${item.url}`,
      time: formatTime(item.lastCheckedAt)
    }))
})

function diagnoseIssue(errorText = '', statusCode = null, eventType = 'down') {
  if (eventType === 'recovery') {
    return '智能提示：服务已恢复正常响应，当前无需额外处理。'
  }
  const err = String(errorText || '').toLowerCase()
  if (err.includes('timed out') || err.includes('timeout')) {
    return '智能提示：目标站点在规定时间内未响应，可能是源站卡顿、网络抖动或跨境访问慢，建议稍后再测并观察是否持续。'
  }
  if (err.includes('unable to connect')) {
    return '智能提示：无法建立网络连接，可能是域名解析异常、目标服务器离线或连接被拒绝。'
  }
  if (typeof statusCode === 'number' && statusCode >= 500) {
    return `智能提示：目标服务器返回 HTTP ${statusCode} 服务端错误，通常由对方网站内部故障或网关异常引起。`
  }
  if (typeof statusCode === 'number' && statusCode >= 400) {
    return `智能提示：目标返回 HTTP ${statusCode}，可能是访问受限、链接失效或防爬虫/防火墙拦截，建议在浏览器打开核对。`
  }
  return '智能提示：检测到访问异常，建议点击对应站点“历史”查看近期波动情况。'
}

function formatMonitor(item) {
  return {
    ...item,
    status: item.status === '正常' ? '正常' :
      item.status === '异常' ? '异常' : '待检测',
    latency: item.latencyMs == null ? '--' : `${item.latencyMs} ms`,
    uptime: '--'
  }
}

function formatTime(value) {
  if (!value) return '--'
  return new Date(value).toLocaleString('zh-CN', {
    hour12: false
  })
}

function formatEmailStatus(status) {
  if (status === 'sent') return '已发送'
  if (status === 'failed') return '发送失败'
  if (status === 'pending') return '待发送'
  return '未触发'
}

function applyPreset(preset) {
  newName.value = preset.name
  newUrl.value = preset.url
}

function copySmartReport() {
  navigator.clipboard?.writeText(smartReportText.value)
  notice.value = '已复制智能健康简报，可直接粘贴分享或汇报'
}

async function apiRequest(path, options = {}, skipWorkspaceHeaders = false) {
  const headers = {
    ...(options.body ? { 'Content-Type': 'application/json' } : {}),
    ...options.headers
  }

  if (!skipWorkspaceHeaders) {
    headers['X-Workspace-Id'] = currentWorkspaceId.value || 'default'
    const key = workspaceKeys.value[currentWorkspaceId.value] || ''
    if (key) {
      headers['X-Workspace-Key'] = key
    }
  }

  const response = await fetch(`${API_BASE}${path}`, {
    ...options,
    headers
  })

  let data
  try {
    data = await response.json()
  } catch {
    throw new Error(`服务器返回了无法解析的数据（HTTP ${response.status}）`)
  }

  if (!response.ok || data.success === false) {
    const err = new Error(data.error || data.message || `请求失败：HTTP ${response.status}`)
    err.status = response.status
    throw err
  }

  return data
}

async function loadPublicStatus() {
  loading.value = true
  publicError.value = ''
  try {
    const data = await apiRequest(
      `/api/public/status/${encodeURIComponent(publicSlugParam.value)}`,
      {},
      true
    )
    publicData.value = data
  } catch (error) {
    publicError.value = error.message
  } finally {
    loading.value = false
  }
}

function exitPublicView() {
  const url = new URL(window.location.href)
  url.searchParams.delete('status')
  window.location.href = url.toString()
}

async function loadWorkspaces() {
  try {
    const data = await apiRequest('/api/workspaces', {}, true)
    if (Array.isArray(data.workspaces) && data.workspaces.length) {
      workspaces.value = data.workspaces
      if (!workspaces.value.some(w => w.id === currentWorkspaceId.value)) {
        currentWorkspaceId.value = workspaces.value[0].id
        localStorage.setItem('wg_workspace_id', currentWorkspaceId.value)
      }
    }
  } catch (error) {
    notice.value = `读取工作区失败：${error.message}`
  }
}

async function switchWorkspace(nextId) {
  const targetWs = workspaces.value.find(w => w.id === nextId)
  if (!targetWs) return

  if (targetWs.requiresKey && !workspaceKeys.value[nextId]) {
    const inputKey = window.prompt(`工作区「${targetWs.name}」受口令保护，请输入访问口令：`)
    if (inputKey === null) return
    workspaceKeys.value = {
      ...workspaceKeys.value,
      [nextId]: inputKey.trim()
    }
    localStorage.setItem('wg_workspace_keys', JSON.stringify(workspaceKeys.value))
  }

  currentWorkspaceId.value = nextId
  localStorage.setItem('wg_workspace_id', nextId)
  monitors.value = []
  apiMonitors.value = []
  sslMonitors.value = []
  alerts.value = []
  await refreshAll()
}

async function createNewWorkspace() {
  const name = newWsName.value.trim()
  const accessKey = newWsKey.value.trim()
  const publicSlug = newWsSlug.value.trim()

  if (!name) {
    notice.value = '请填写工作区名称'
    return
  }

  loading.value = true
  try {
    const created = await apiRequest(
      '/api/workspaces',
      {
        method: 'POST',
        body: JSON.stringify({ name, accessKey, publicSlug })
      },
      true
    )

    const ws = created.workspace
    if (accessKey) {
      workspaceKeys.value = {
        ...workspaceKeys.value,
        [ws.id]: accessKey
      }
      localStorage.setItem('wg_workspace_keys', JSON.stringify(workspaceKeys.value))
    }

    showWorkspaceModal.value = false
    newWsName.value = ''
    newWsKey.value = ''
    newWsSlug.value = ''

    await loadWorkspaces()
    currentWorkspaceId.value = ws.id
    localStorage.setItem('wg_workspace_id', ws.id)
    notice.value = `已创建并切换到工作区「${ws.name}」`
    await refreshAll()
  } catch (error) {
    notice.value = `创建工作区失败：${error.message}`
  } finally {
    loading.value = false
  }
}

function copyPublicLink() {
  navigator.clipboard?.writeText(publicShareUrl.value)
  notice.value = `已复制公开状态页链接：${publicShareUrl.value}`
}

async function loadMonitors(showMessage = false) {
  loading.value = true

  try {
    const data = await apiRequest('/api/monitors')
    monitors.value = (data.monitors || []).map(formatMonitor)

    if (showMessage) {
      notice.value = `已从「${currentWorkspace.value.name}」加载 ${monitors.value.length} 个监测目标`
    }
  } catch (error) {
    if (error.status === 401) {
      const updated = { ...workspaceKeys.value }
      delete updated[currentWorkspaceId.value]
      workspaceKeys.value = updated
      localStorage.setItem('wg_workspace_keys', JSON.stringify(updated))
    }
    notice.value = `读取监测列表失败：${error.message}`
  } finally {
    loading.value = false
  }
}

async function loadApiMonitors(showMessage = false) {
  try {
    const data = await apiRequest('/api/api-monitors')
    apiMonitors.value = data.monitors || []
    if (showMessage) {
      notice.value = `已加载 ${apiMonitors.value.length} 个 API 监测目标`
    }
  } catch (error) {
    notice.value = `读取 API 监测失败：${error.message}`
  }
}

async function loadSslMonitors(showMessage = false) {
  try {
    const data = await apiRequest('/api/ssl-monitors')
    sslMonitors.value = data.monitors || []
    if (showMessage) {
      notice.value = `已加载 ${sslMonitors.value.length} 个 SSL 证书监测目标`
    }
  } catch (error) {
    notice.value = `读取 SSL 监测失败：${error.message}`
  }
}

async function loadAlerts(showMessage = false) {
  try {
    const data = await apiRequest('/api/alerts?limit=50')
    alerts.value = data.alerts || []

    if (showMessage) {
      notice.value = `已加载 ${alerts.value.length} 条告警事件`
    }
  } catch (error) {
    notice.value = `读取告警记录失败：${error.message}`
  }
}

async function addMonitor() {
  const name = newName.value.trim()
  let url = newUrl.value.trim()

  if (!name || !url) {
    notice.value = '请填写网站名称和网址'
    return
  }

  try {
    const parsed = new URL(url)

    if (!['http:', 'https:'].includes(parsed.protocol)) {
      notice.value = '网址必须使用 HTTP 或 HTTPS'
      return
    }

    url = parsed.href
  } catch {
    notice.value = '请输入有效网址，例如 https://example.com'
    return
  }

  loading.value = true

  try {
    const created = await apiRequest('/api/monitors', {
      method: 'POST',
      body: JSON.stringify({ name, url })
    })

    const monitor = created.monitor

    notice.value = `已添加「${name}」，正在执行首次检测……`
    showAddModal.value = false
    newName.value = ''
    newUrl.value = ''

    await Promise.all([loadMonitors(), loadAlerts()])
    await checkMonitor(monitor, false)
  } catch (error) {
    notice.value = `添加失败：${error.message}`
  } finally {
    loading.value = false
  }
}

async function checkMonitor(item, showNotice = true) {
  if (!item?.id) return

  if (busyIds.value.includes(item.id)) return
  busyIds.value.push(item.id)

  try {
    const data = await apiRequest('/api/check', {
      method: 'POST',
      body: JSON.stringify({
        monitorId: item.id,
        url: item.url
      })
    })

    await Promise.all([loadMonitors(), loadAlerts()])

    if (showNotice) {
      notice.value = data.available
        ? `检测完成：${item.name} 正常，响应时间 ${data.latencyMs} ms`
        : `检测完成：${item.name} 无法访问（${diagnoseIssue(data.error, data.statusCode, 'down')}）`
    }

    if (showHistoryModal.value && selectedMonitor.value?.id === item.id) {
      await loadHistory(item)
    }
  } catch (error) {
    notice.value = `检测失败：${error.message}`
  } finally {
    busyIds.value = busyIds.value.filter(id => id !== item.id)
  }
}

async function deleteMonitor(item) {
  if (!item?.id) return

  const confirmed = window.confirm(
    `确定删除「${item.name}」吗？\n该网站的全部历史检测记录也会一并删除。`
  )

  if (!confirmed) return

  try {
    await apiRequest(`/api/monitors/${encodeURIComponent(item.id)}`, {
      method: 'DELETE'
    })

    monitors.value = monitors.value.filter(m => m.id !== item.id)
    await loadAlerts()
    notice.value = `已删除监测目标：${item.name}`

    if (selectedMonitor.value?.id === item.id) {
      showHistoryModal.value = false
    }
  } catch (error) {
    notice.value = `删除失败：${error.message}`
  }
}

// API 监测操作
async function addApiMonitor() {
  const name = apiName.value.trim()
  const url = apiUrl.value.trim()
  if (!name || !url) {
    notice.value = '请填写 API 名称和接口地址'
    return
  }

  loading.value = true
  try {
    const res = await apiRequest('/api/api-monitors', {
      method: 'POST',
      body: JSON.stringify({
        name,
        url,
        method: apiMethod.value,
        expectedStatus: Number(apiExpectedStatus.value || 200),
        keyword: apiKeyword.value.trim()
      })
    })
    showAddApiModal.value = false
    apiName.value = ''
    apiUrl.value = ''
    apiMethod.value = 'GET'
    apiExpectedStatus.value = 200
    apiKeyword.value = ''
    await loadApiMonitors()
    if (res.monitor) {
      await checkApiMonitor(res.monitor, true)
    }
  } catch (error) {
    notice.value = `添加 API 监测失败：${error.message}`
  } finally {
    loading.value = false
  }
}

async function checkApiMonitor(item, showNotice = true) {
  if (!item?.id || busyIds.value.includes(item.id)) return
  busyIds.value.push(item.id)
  try {
    const data = await apiRequest('/api/api-monitors/check', {
      method: 'POST',
      body: JSON.stringify({ id: item.id })
    })
    await loadApiMonitors()
    if (showNotice) {
      const m = data.monitor
      notice.value = data.available
        ? `API 检测正常：${m.name}（HTTP ${m.statusCode}，${m.latencyMs} ms）`
        : `API 检测异常：${m.name}（${m.error || '请求未通过'}）`
    }
  } catch (error) {
    notice.value = `API 检测失败：${error.message}`
  } finally {
    busyIds.value = busyIds.value.filter(id => id !== item.id)
  }
}

async function deleteApiMonitor(item) {
  if (!item?.id || !window.confirm(`确定删除 API 监测「${item.name}」吗？`)) return
  try {
    await apiRequest(`/api/api-monitors/${encodeURIComponent(item.id)}`, { method: 'DELETE' })
    apiMonitors.value = apiMonitors.value.filter(m => m.id !== item.id)
    notice.value = `已删除 API 监测：${item.name}`
  } catch (error) {
    notice.value = `删除失败：${error.message}`
  }
}

// SSL 证书监测操作
async function addSslMonitor() {
  const name = sslName.value.trim()
  const domain = sslDomain.value.trim()
  if (!name || !domain) {
    notice.value = '请填写证书名称和域名'
    return
  }

  loading.value = true
  try {
    const res = await apiRequest('/api/ssl-monitors', {
      method: 'POST',
      body: JSON.stringify({ name, domain })
    })
    showAddSslModal.value = false
    sslName.value = ''
    sslDomain.value = ''
    await loadSslMonitors()
    if (res.monitor) {
      await checkSslMonitor(res.monitor, true)
    }
  } catch (error) {
    notice.value = `添加 SSL 监测失败：${error.message}`
  } finally {
    loading.value = false
  }
}

async function checkSslMonitor(item, showNotice = true) {
  if (!item?.id || busyIds.value.includes(item.id)) return
  busyIds.value.push(item.id)
  try {
    const data = await apiRequest('/api/ssl-monitors/check', {
      method: 'POST',
      body: JSON.stringify({ id: item.id })
    })
    await loadSslMonitors()
    if (showNotice) {
      const m = data.monitor
      const daysText = m.daysRemaining != null ? `剩余 ${m.daysRemaining} 天` : 'HTTPS 正常'
      notice.value = `SSL 检查完成：${m.name}（${m.status} · ${daysText}）`
    }
  } catch (error) {
    notice.value = `SSL 检查失败：${error.message}`
  } finally {
    busyIds.value = busyIds.value.filter(id => id !== item.id)
  }
}

async function deleteSslMonitor(item) {
  if (!item?.id || !window.confirm(`确定删除 SSL 监测「${item.name}」吗？`)) return
  try {
    await apiRequest(`/api/ssl-monitors/${encodeURIComponent(item.id)}`, { method: 'DELETE' })
    sslMonitors.value = sslMonitors.value.filter(m => m.id !== item.id)
    notice.value = `已删除 SSL 监测：${item.name}`
  } catch (error) {
    notice.value = `删除失败：${error.message}`
  }
}

async function loadHistory(item) {
  selectedMonitor.value = item
  historyRecords.value = []

  try {
    const data = await apiRequest(
      `/api/monitors/${encodeURIComponent(item.id)}/history?limit=50`
    )
    historyRecords.value = data.records || []
  } catch (error) {
    notice.value = `读取历史记录失败：${error.message}`
  }
}

async function openHistory(item) {
  await loadHistory(item)
  showHistoryModal.value = true
}

async function refreshAll() {
  await Promise.all([
    loadMonitors(true),
    loadAlerts(false),
    loadApiMonitors(false),
    loadSslMonitors(false)
  ])
}

function selectNav(name) {
  activeNav.value = name
  notice.value = ''

  if (name === '异常记录') {
    loadAlerts(true)
  } else if (name === '网站监测') {
    loadMonitors(true)
  } else if (name === 'API 监测') {
    loadApiMonitors(true)
  } else if (name === 'SSL 证书') {
    loadSslMonitors(true)
  }
}

onMounted(async () => {
  if (isPublicView.value) {
    await loadPublicStatus()
    return
  }
  await loadWorkspaces()
  await Promise.all([
    loadMonitors(),
    loadAlerts(),
    loadApiMonitors(),
    loadSslMonitors()
  ])
})
</script>

<template>
  <!-- 公开只读状态页 -->
  <div v-if="isPublicView" class="page-container" style="max-width:1020px;margin:0 auto;padding:32px 20px">
    <section class="welcome-section">
      <div>
        <div class="eyebrow">WEBGUARD PUBLIC STATUS PAGE</div>
        <h1>{{ publicData?.workspace?.name || '系统运行状态' }}</h1>
        <p>对外公开只读服务状态看板 · 每 5 分钟自动巡检更新</p>
      </div>
      <div style="display:flex;gap:10px;flex-wrap:wrap">
        <button class="secondary-button" @click="loadPublicStatus" :disabled="loading">
          {{ loading ? '刷新中…' : '↻ 刷新状态' }}
        </button>
        <button class="primary-button" @click="exitPublicView">
          进入管理控制台
        </button>
      </div>
    </section>

    <div v-if="publicError" class="notice">
      <span>{{ publicError }}</span>
    </div>

    <template v-else-if="publicData">
      <section class="stats-grid" style="grid-template-columns:repeat(auto-fit,minmax(170px,1fr))">
        <article class="stat-card">
          <div class="stat-top"><span>整体服务状态</span></div>
          <div class="stat-number" style="font-size:22px">{{ publicData.summary.overallStatus }}</div>
          <div class="stat-foot">更新于 {{ formatTime(publicData.generatedAt) }}</div>
        </article>
        <article class="stat-card">
          <div class="stat-top"><span>当前可用率</span></div>
          <div class="stat-number" style="font-size:22px">{{ publicData.summary.availabilityRate }}</div>
          <div class="stat-foot">正常 {{ publicData.summary.healthy }} / 总计 {{ publicData.summary.total }}</div>
        </article>
        <article class="stat-card">
          <div class="stat-top"><span>运行正常</span></div>
          <div class="stat-number">{{ publicData.summary.healthy }}</div>
          <div class="stat-foot">在线可用服务</div>
        </article>
        <article class="stat-card">
          <div class="stat-top"><span>当前异常</span></div>
          <div class="stat-number">{{ publicData.summary.down }}</div>
          <div class="stat-foot">正在恢复中的异常服务</div>
        </article>
      </section>

      <article class="panel monitor-panel" style="margin-bottom:20px">
        <div class="panel-header">
          <div>
            <h2>服务可用性列表</h2>
            <p>只读公开视图</p>
          </div>
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>服务名称</th>
                <th>运行状态</th>
                <th>响应延迟</th>
                <th>最近检测时间</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="m in publicData.monitors" :key="m.id">
                <td>
                  <div class="target-name">{{ m.name }}</div>
                  <div class="target-url">{{ m.url }}</div>
                </td>
                <td>
                  <span
                    class="status-pill"
                    :class="m.status === '正常' ? 'status-ok' : 'status-pending'"
                  >
                    <span class="status-dot"></span>
                    {{ m.status }}
                  </span>
                </td>
                <td class="numeric">{{ m.latencyMs == null ? '--' : `${m.latencyMs} ms` }}</td>
                <td>{{ formatTime(m.lastCheckedAt) }}</td>
              </tr>
              <tr v-if="!publicData.monitors.length">
                <td colspan="4" style="text-align:center;color:#9ba5b4;padding:28px">
                  该状态页暂无公开监测目标
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </article>

      <article class="panel monitor-panel" style="margin-bottom:20px">
        <div class="panel-header">
          <div>
            <h2>近期状态公告</h2>
            <p>最近 10 条异常与恢复通告</p>
          </div>
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>状态</th>
                <th>服务</th>
                <th>通告说明</th>
                <th>时间</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="inc in publicData.recentIncidents" :key="inc.id">
                <td>
                  <span
                    class="status-pill"
                    :class="inc.eventType === 'recovery' ? 'status-ok' : 'status-pending'"
                  >
                    {{ inc.eventType === 'recovery' ? '已恢复' : '异常中' }}
                  </span>
                </td>
                <td>{{ inc.monitorName }}</td>
                <td>{{ inc.message }}</td>
                <td>{{ formatTime(inc.createdAt) }}</td>
              </tr>
              <tr v-if="!publicData.recentIncidents.length">
                <td colspan="4" style="text-align:center;color:#9ba5b4;padding:24px">
                  近期运行平稳，无异常通告
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </article>

      <article class="panel monitor-panel">
        <div class="panel-header">
          <div>
            <h2>谁适合使用 WebGuard？常见应用需求</h2>
            <p>面向个人创作者、小微业务与活动项目的零成本可用性守护</p>
          </div>
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>适用人群 / 场景</th>
                <th>常见烦恼</th>
                <th>WebGuard 应对方式</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="scene in useCases" :key="scene.role">
                <td><strong>{{ scene.role }}</strong></td>
                <td>{{ scene.pain }}</td>
                <td>{{ scene.solution }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </article>
    </template>
  </div>

  <!-- 管理控制台模式 -->
  <div v-else class="app-shell">
    <aside class="sidebar">
      <div class="brand">
        <div class="brand-mark">W</div>
        <div>
          <div class="brand-name">WebGuard</div>
          <div class="brand-subtitle">MONITORING PLATFORM</div>
        </div>
      </div>

      <div style="padding:0 14px 12px">
        <div class="nav-caption" style="padding-left:0;margin-bottom:6px">当前工作区（数据隔离）</div>
        <select
          :value="currentWorkspaceId"
          @change="switchWorkspace($event.target.value)"
          style="width:100%;padding:8px 10px;border-radius:8px;border:1px solid #d9e1ec;background:#fff;font-size:12px;margin-bottom:8px"
        >
          <option v-for="ws in workspaces" :key="ws.id" :value="ws.id">
            {{ ws.name }}{{ ws.requiresKey ? ' 🔒' : '' }}
          </option>
        </select>
        <div style="display:flex;gap:6px">
          <button
            class="secondary-button"
            style="flex:1;padding:6px 8px;font-size:11px"
            @click="showWorkspaceModal = true"
          >
            ＋ 新建分组
          </button>
          <button
            class="secondary-button"
            style="flex:1;padding:6px 8px;font-size:11px"
            @click="copyPublicLink"
          >
            分享状态页
          </button>
        </div>
      </div>

      <div class="nav-caption">工作空间</div>

      <nav class="navigation">
        <button
          v-for="item in navItems"
          :key="item.name"
          class="nav-item"
          :class="{ active: activeNav === item.name }"
          @click="selectNav(item.name)"
        >
          <span class="nav-icon">{{ item.icon }}</span>
          <span>{{ item.name }}</span>
          <span v-if="item.name === '异常记录'" class="nav-count">
            {{ openIncidentCount }}
          </span>
        </button>
      </nav>

      <div class="sidebar-bottom">
        <div class="system-card">
          <div class="system-dot"></div>
          <div>
            <strong>{{ currentWorkspace.name }}</strong>
            <span>Cloudflare D1 · 数据隔离已启用</span>
          </div>
        </div>
        <div class="sidebar-footer">WebGuard · Version 2.3</div>
      </div>
    </aside>

    <main class="main-content">
      <header class="topbar">
        <div class="breadcrumb">
          <span>{{ currentWorkspace.name }}</span>
          <span class="breadcrumb-separator">/</span>
          <strong>{{ activeNav }}</strong>
        </div>

        <div class="topbar-right">
          <a
            :href="publicShareUrl"
            target="_blank"
            rel="noopener"
            class="text-button"
            style="margin-right:12px"
          >
            打开公开状态页 ↗
          </a>
          <span class="demo-label">
            <span class="demo-dot"></span>
            LIVE DATA
          </span>
          <div class="avatar">WG</div>
        </div>
      </header>

      <div class="page-container">
        <section class="welcome-section">
          <div>
            <div class="eyebrow">WEBSITE OPERATIONS CENTER · {{ currentWorkspace.name }}</div>
            <h1>
              {{
                activeNav === '异常记录'
                  ? '异常与告警记录'
                  : activeNav === '网站监测'
                    ? '网站监测管理'
                    : activeNav === 'API 监测'
                      ? 'API 接口可用性监测'
                      : activeNav === 'SSL 证书'
                        ? 'SSL 证书到期与状态监测'
                        : activeNav === '系统设置'
                          ? '系统设置、应用场景与零成本架构'
                          : '监测总览'
              }}
            </h1>
            <p>
              {{
                activeNav === '异常记录'
                  ? '查看当前工作区网站宕机、恢复事件、通俗故障提示以及邮件告警状态。'
                  : activeNav === '网站监测'
                    ? '集中管理当前工作区监测站点，支持手动检测、查看历史与删除。'
                    : activeNav === 'API 监测'
                      ? '支持状态码与响应关键字校验，定时自动巡检接口健康状态。'
                      : activeNav === 'SSL 证书'
                        ? '自动检测 HTTPS 连通性与证书剩余有效期，临近到期提前预警。'
                        : activeNav === '系统设置'
                          ? '查看工作区隔离信息、公开状态页地址、大众应用场景与零成本架构说明。'
                          : '集中查看当前工作区网站运行状态，搭配智能辅助减少盯屏与排查烦恼。'
              }}
            </p>
          </div>

          <div style="display:flex;gap:10px;flex-wrap:wrap">
            <button class="secondary-button" @click="copySmartReport">
              复制健康简报
            </button>
            <button class="secondary-button" @click="refreshAll" :disabled="loading">
              {{ loading ? '加载中…' : '↻ 刷新数据' }}
            </button>
            <button
              v-if="activeNav === 'API 监测'"
              class="primary-button"
              @click="showAddApiModal = true"
            >
              <span>＋</span>
              添加 API 监测
            </button>
            <button
              v-else-if="activeNav === 'SSL 证书'"
              class="primary-button"
              @click="showAddSslModal = true"
            >
              <span>＋</span>
              添加 SSL 域名
            </button>
            <button
              v-else
              class="primary-button"
              @click="showAddModal = true"
            >
              <span>＋</span>
              添加监测目标
            </button>
          </div>
        </section>

        <div v-if="notice" class="notice">
          <span>{{ notice }}</span>
          <button @click="notice = ''">×</button>
        </div>

        <!-- API 监测视图 -->
        <template v-if="activeNav === 'API 监测'">
          <article class="panel monitor-panel">
            <div class="panel-header">
              <div>
                <h2>API 接口监测列表</h2>
                <p>当前工作区共 {{ apiMonitors.length }} 个接口（含每 5 分钟自动巡检）</p>
              </div>
              <button class="primary-button" @click="showAddApiModal = true">
                ＋ 添加 API 监测
              </button>
            </div>

            <div class="table-wrap">
              <table>
                <thead>
                  <tr>
                    <th>接口名称与地址</th>
                    <th>规则</th>
                    <th>状态</th>
                    <th>状态码 / 延迟</th>
                    <th>说明</th>
                    <th>操作</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="api in apiMonitors" :key="api.id">
                    <td>
                      <div class="target-name">{{ api.name }}</div>
                      <div class="target-url">{{ api.url }}</div>
                    </td>
                    <td>
                      <div>方法：{{ api.method }} · 期望 {{ api.expectedStatus }}</div>
                      <div class="target-url">
                        关键字：{{ api.keyword ? `包含「${api.keyword}」` : '无' }}
                      </div>
                    </td>
                    <td>
                      <span
                        class="status-pill"
                        :class="api.status === '正常' ? 'status-ok' : 'status-pending'"
                      >
                        <span class="status-dot"></span>
                        {{ api.status }}
                      </span>
                    </td>
                    <td class="numeric">
                      {{ api.statusCode ?? '--' }} / {{ api.latencyMs == null ? '--' : `${api.latencyMs} ms` }}
                    </td>
                    <td>{{ api.error || '响应符合预期' }}</td>
                    <td>
                      <div style="display:flex;gap:8px;align-items:center">
                        <button
                          class="text-button"
                          :disabled="busyIds.includes(api.id)"
                          @click="checkApiMonitor(api)"
                        >
                          {{ busyIds.includes(api.id) ? '检测中…' : '检测' }}
                        </button>
                        <button
                          class="text-button"
                          style="color:#d45b5b"
                          @click="deleteApiMonitor(api)"
                        >
                          删除
                        </button>
                      </div>
                    </td>
                  </tr>
                  <tr v-if="!apiMonitors.length">
                    <td colspan="6" style="text-align:center;color:#9ba5b4;padding:30px">
                      当前工作区暂无 API 监测目标，点击右上角“添加 API 监测”开始
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </article>
        </template>

        <!-- SSL 证书监测视图 -->
        <template v-else-if="activeNav === 'SSL 证书'">
          <article class="panel monitor-panel">
            <div class="panel-header">
              <div>
                <h2>SSL 证书有效期监测</h2>
                <p>当前工作区共 {{ sslMonitors.length }} 个域名（≤ 14 天提示即将到期）</p>
              </div>
              <button class="primary-button" @click="showAddSslModal = true">
                ＋ 添加 SSL 域名
              </button>
            </div>

            <div class="table-wrap">
              <table>
                <thead>
                  <tr>
                    <th>名称与域名</th>
                    <th>证书状态</th>
                    <th>剩余天数</th>
                    <th>到期时间 / 签发信息</th>
                    <th>操作</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="ssl in sslMonitors" :key="ssl.id">
                    <td>
                      <div class="target-name">{{ ssl.name }}</div>
                      <div class="target-url">https://{{ ssl.domain }}</div>
                    </td>
                    <td>
                      <span
                        class="status-pill"
                        :class="ssl.status === '正常' ? 'status-ok' : 'status-pending'"
                      >
                        <span class="status-dot"></span>
                        {{ ssl.status }}
                      </span>
                    </td>
                    <td class="numeric">
                      {{ ssl.daysRemaining == null ? '--' : `${ssl.daysRemaining} 天` }}
                    </td>
                    <td>
                      <div>到期：{{ ssl.expiresAt ? formatTime(ssl.expiresAt) : '--' }}</div>
                      <div class="target-url">{{ ssl.error || ssl.issuer || '--' }}</div>
                    </td>
                    <td>
                      <div style="display:flex;gap:8px;align-items:center">
                        <button
                          class="text-button"
                          :disabled="busyIds.includes(ssl.id)"
                          @click="checkSslMonitor(ssl)"
                        >
                          {{ busyIds.includes(ssl.id) ? '检查中…' : '检查' }}
                        </button>
                        <button
                          class="text-button"
                          style="color:#d45b5b"
                          @click="deleteSslMonitor(ssl)"
                        >
                          删除
                        </button>
                      </div>
                    </td>
                  </tr>
                  <tr v-if="!sslMonitors.length">
                    <td colspan="5" style="text-align:center;color:#9ba5b4;padding:30px">
                      当前工作区暂无 SSL 证书监测域名，点击右上角“添加 SSL 域名”开始
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </article>
        </template>

        <!-- 异常记录视图 -->
        <template v-else-if="activeNav === '异常记录'">
          <article class="panel monitor-panel">
            <div class="panel-header">
              <div>
                <h2>告警事件明细与智能诊断</h2>
                <p>当前工作区 · {{ currentWorkspace.name }}（最新 50 条）</p>
              </div>
              <div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap">
                <button class="text-button" @click="alertFilter = 'all'">
                  全部 ({{ alerts.length }})
                </button>
                <button class="text-button" @click="alertFilter = 'down'">
                  仅异常 ({{ alerts.filter(a => a.eventType === 'down').length }})
                </button>
                <button class="text-button" @click="alertFilter = 'recovery'">
                  仅恢复 ({{ alerts.filter(a => a.eventType === 'recovery').length }})
                </button>
              </div>
            </div>

            <div class="table-wrap">
              <table>
                <thead>
                  <tr>
                    <th>事件类型</th>
                    <th>监测目标</th>
                    <th>说明 / 智能排查提示</th>
                    <th>邮件状态</th>
                    <th>触发时间</th>
                    <th>恢复时间</th>
                  </tr>
                </thead>

                <tbody>
                  <tr v-for="alert in filteredAlerts" :key="alert.id">
                    <td>
                      <span
                        class="status-pill"
                        :class="alert.eventType === 'recovery' ? 'status-ok' : 'status-pending'"
                      >
                        <span class="status-dot"></span>
                        {{ alert.eventType === 'recovery' ? '恢复正常' : '服务异常' }}
                      </span>
                    </td>

                    <td>
                      <div class="target-name">{{ alert.monitorName }}</div>
                      <div class="target-url">{{ alert.monitorUrl }}</div>
                    </td>

                    <td>
                      <div>{{ alert.message }}</div>
                      <div class="target-url" style="color:#4a5568;margin-top:4px">
                        {{ diagnoseIssue(alert.error, alert.statusCode, alert.eventType) }}
                      </div>
                      <div v-if="alert.emailError" class="target-url" style="color:#d45b5b">
                        邮件错误：{{ alert.emailError }}
                      </div>
                    </td>

                    <td>
                      {{ formatEmailStatus(alert.emailStatus) }}
                    </td>

                    <td>{{ formatTime(alert.createdAt) }}</td>
                    <td>{{ alert.resolvedAt ? formatTime(alert.resolvedAt) : '未恢复' }}</td>
                  </tr>

                  <tr v-if="!filteredAlerts.length">
                    <td colspan="6" style="text-align:center;color:#9ba5b4;padding:30px">
                      当前工作区暂无符合条件的告警记录
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </article>
        </template>

        <!-- 网站监测视图 -->
        <template v-else-if="activeNav === '网站监测'">
          <article class="panel monitor-panel">
            <div class="panel-header">
              <div>
                <h2>全部监测目标</h2>
                <p>当前工作区共 {{ monitors.length }} 个已登记目标（上限 20 个）</p>
              </div>
              <button class="text-button" @click="activeNav = '总览'">
                ← 返回总览
              </button>
            </div>

            <div class="table-wrap">
              <table>
                <thead>
                  <tr>
                    <th>监测目标</th>
                    <th>状态</th>
                    <th>响应时间</th>
                    <th>操作</th>
                  </tr>
                </thead>

                <tbody>
                  <tr v-for="item in monitors" :key="item.id">
                    <td>
                      <div class="target-name">{{ item.name }}</div>
                      <div class="target-url">{{ item.url }}</div>
                    </td>

                    <td>
                      <span
                        class="status-pill"
                        :class="item.status === '正常' ? 'status-ok' : 'status-pending'"
                      >
                        <span class="status-dot"></span>
                        {{ item.status }}
                      </span>
                    </td>

                    <td class="numeric">{{ item.latency }}</td>

                    <td>
                      <div style="display:flex;gap:8px;align-items:center">
                        <button
                          class="text-button"
                          :disabled="busyIds.includes(item.id)"
                          @click="checkMonitor(item)"
                        >
                          {{ busyIds.includes(item.id) ? '检测中…' : '检测' }}
                        </button>
                        <button class="text-button" @click="openHistory(item)">
                          历史
                        </button>
                        <button
                          class="text-button"
                          style="color:#d45b5b"
                          @click="deleteMonitor(item)"
                        >
                          删除
                        </button>
                      </div>
                    </td>
                  </tr>

                  <tr v-if="!monitors.length">
                    <td colspan="4" style="text-align:center;color:#9ba5b4;padding:30px">
                      {{ loading ? '正在读取数据库…' : '当前工作区暂无监测目标，请点击右上角添加' }}
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </article>
        </template>

        <!-- 系统设置视图 -->
        <template v-else-if="activeNav === '系统设置'">
          <article class="panel monitor-panel" style="margin-bottom:20px">
            <div class="panel-header">
              <div>
                <h2>工作区隔离与公开状态页</h2>
                <p>当前工作区：{{ currentWorkspace.name }}</p>
              </div>
              <button class="primary-button" @click="copyPublicLink">
                复制公开状态页链接
              </button>
            </div>

            <div class="table-wrap">
              <table>
                <tbody>
                  <tr>
                    <td><strong>当前工作区名称</strong></td>
                    <td>{{ currentWorkspace.name }}（ID: {{ currentWorkspace.id }}）</td>
                  </tr>
                  <tr>
                    <td><strong>对外公开状态页链接</strong></td>
                    <td>
                      <a :href="publicShareUrl" target="_blank" rel="noopener">{{ publicShareUrl }}</a>
                    </td>
                  </tr>
                  <tr>
                    <td><strong>数据隔离机制</strong></td>
                    <td>按工作区隔离监测目标与告警明细；新建工作区可设独立访问口令</td>
                  </tr>
                  <tr>
                    <td><strong>免费额度与清理策略</strong></td>
                    <td>每工作区上限 20 个站点；每次巡检自动清理 7 天前历史明细；手动检测 15 秒冷却防刷</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </article>

          <article class="panel monitor-panel" style="margin-bottom:20px">
            <div class="panel-header">
              <div>
                <h2>普罗大众应用场景与需求应对</h2>
                <p>帮助普通创作者、小微业务与活动项目减少盯屏与排查烦恼</p>
              </div>
            </div>

            <div class="table-wrap">
              <table>
                <thead>
                  <tr>
                    <th>典型用户 / 场景</th>
                    <th>核心需求与烦恼</th>
                    <th>WebGuard 智能辅助应对</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="scene in useCases" :key="scene.role">
                    <td><strong>{{ scene.role }}</strong></td>
                    <td>{{ scene.pain }}</td>
                    <td>{{ scene.solution }}</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </article>

          <article class="panel monitor-panel">
            <div class="panel-header">
              <div>
                <h2>零成本云原生架构说明</h2>
                <p>纯免费层 Serverless 方案，无需本地服务器或付费域名</p>
              </div>
            </div>

            <div class="table-wrap">
              <table>
                <tbody>
                  <tr>
                    <td><strong>边缘计算与定时巡检</strong></td>
                    <td>Cloudflare Workers + Cron Triggers（每 5 分钟自动巡检网站、API 与 SSL 证书）</td>
                  </tr>
                  <tr>
                    <td><strong>关系型数据存储</strong></td>
                    <td>Cloudflare D1（存储工作区、网站/API/SSL 监测、历史明细与告警事件，自动清理 7 天前明细）</td>
                  </tr>
                  <tr>
                    <td><strong>前端托管与公开看板</strong></td>
                    <td>Cloudflare Pages + Vue 3（支持多工作区切换/口令隔离与只读公开状态页分享）</td>
                  </tr>
                  <tr>
                    <td><strong>状态跃迁邮件通知</strong></td>
                    <td>Resend 免费层（仅在异常触发或恢复正常时通知，避免日常无意义邮件打扰）</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </article>
        </template>

        <!-- 默认总览视图 -->
        <template v-else>
          <section class="stats-grid">
            <article class="stat-card">
              <div class="stat-top">
                <span>监测目标</span>
                <span class="stat-icon blue">◎</span>
              </div>
              <div class="stat-number">{{ monitors.length }}</div>
              <div class="stat-foot">当前工作区登记的网站目标</div>
            </article>

            <article class="stat-card">
              <div class="stat-top">
                <span>运行正常</span>
                <span class="stat-icon green">✓</span>
              </div>
              <div class="stat-number">{{ onlineCount }}</div>
              <div class="stat-foot">最近一次检测正常的网站</div>
            </article>

            <article class="stat-card">
              <div class="stat-top">
                <span>平均响应时间</span>
                <span class="stat-icon purple">◷</span>
              </div>
              <div class="stat-number">
                {{ averageLatency }}<span v-if="averageLatency !== '--'" class="unit">ms</span>
              </div>
              <div class="stat-foot">基于各网站最近一次检测</div>
            </article>

            <article class="stat-card">
              <div class="stat-top">
                <span>未恢复异常</span>
                <span class="stat-icon orange">!</span>
              </div>
              <div class="stat-number">{{ openIncidentCount }}</div>
              <div class="stat-foot">当前仍处于异常状态的事件</div>
            </article>
          </section>

          <section class="content-grid">
            <article class="panel monitor-panel">
              <div class="panel-header">
                <div>
                  <h2>网站监测目标</h2>
                  <p>所属工作区：{{ currentWorkspace.name }}</p>
                </div>
                <button class="text-button" @click="activeNav = '网站监测'">
                  查看全部 →
                </button>
              </div>

              <div class="table-wrap">
                <table>
                  <thead>
                    <tr>
                      <th>监测目标</th>
                      <th>状态</th>
                      <th>响应时间</th>
                      <th>操作</th>
                    </tr>
                  </thead>

                  <tbody>
                    <tr v-for="item in monitors" :key="item.id">
                      <td>
                        <div class="target-name">{{ item.name }}</div>
                        <div class="target-url">{{ item.url }}</div>
                      </td>

                      <td>
                        <span
                          class="status-pill"
                          :class="item.status === '正常' ? 'status-ok' : 'status-pending'"
                        >
                          <span class="status-dot"></span>
                          {{ item.status }}
                        </span>
                      </td>

                      <td class="numeric">{{ item.latency }}</td>

                      <td>
                        <div style="display:flex;gap:8px;align-items:center">
                          <button
                            class="text-button"
                            :disabled="busyIds.includes(item.id)"
                            @click="checkMonitor(item)"
                          >
                            {{ busyIds.includes(item.id) ? '检测中…' : '检测' }}
                          </button>
                          <button class="text-button" @click="openHistory(item)">
                            历史
                          </button>
                          <button
                            class="text-button"
                            style="color:#d45b5b"
                            @click="deleteMonitor(item)"
                          >
                            删除
                          </button>
                        </div>
                      </td>
                    </tr>

                    <tr v-if="!monitors.length">
                      <td colspan="4" style="text-align:center;color:#9ba5b4;padding:30px">
                        {{ loading ? '正在读取数据库…' : '当前工作区暂无监测目标，请点击右上角添加' }}
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>

              <div class="panel-note">
                <span>ⓘ</span>
                {{ smartAdviceSummary }}
              </div>
            </article>

            <article class="panel event-panel">
              <div class="panel-header">
                <div>
                  <h2>近期事件</h2>
                  <p>根据当前工作区告警与检测生成</p>
                </div>
                <span class="event-total">{{ events.length }} 条</span>
              </div>

              <div class="event-list">
                <div v-for="(event, index) in events" :key="index" class="event-item">
                  <div class="event-marker" :class="event.type">
                    {{ event.type === 'success' ? '✓' : '!' }}
                  </div>
                  <div class="event-body">
                    <strong>{{ event.title }}</strong>
                    <span>{{ event.detail }}</span>
                    <time>{{ event.time }}</time>
                  </div>
                </div>

                <div v-if="!events.length" style="color:#9ba5b4;font-size:11px;padding:15px 0">
                  暂无检测事件
                </div>
              </div>
            </article>
          </section>

          <section class="bottom-grid">
            <article class="panel performance-panel">
              <div class="panel-header">
                <div>
                  <h2>智能体检与简报助手</h2>
                  <p>自动提炼当前工作区状态，减少人工汇总烦恼</p>
                </div>
                <button class="text-button" @click="copySmartReport">复制简报</button>
              </div>

              <div class="ssl-empty">
                <div class="ssl-shield">↗</div>
                <strong>{{ smartAdviceSummary }}</strong>
                <span>
                  最慢站点：{{ slowestMonitor ? `${slowestMonitor.name}（${slowestMonitor.latencyMs} ms）` : '暂无数据' }}
                </span>
              </div>
            </article>

            <article class="panel ssl-panel">
              <div class="panel-header">
                <div>
                  <h2>API 与 SSL 监测概览</h2>
                  <p>已接入接口与证书监测模块</p>
                </div>
                <button class="text-button" @click="activeNav = 'SSL 证书'">查看证书 →</button>
              </div>

              <div class="ssl-empty">
                <div class="ssl-shield">◇</div>
                <strong>API {{ apiMonitors.length }} 个 · SSL {{ sslMonitors.length }} 个</strong>
                <span>
                  点击左侧“API 监测”或“SSL 证书”可添加接口断言与域名证书有效期检查。
                </span>
              </div>
            </article>
          </section>
        </template>

        <footer class="page-footer">
          <span>© 2026 WebGuard. All rights reserved.</span>
          <span>轻量级网站监测与智能运维平台</span>
        </footer>
      </div>
    </main>

    <!-- 新建工作区弹窗 -->
    <div v-if="showWorkspaceModal" class="modal-overlay" @click.self="showWorkspaceModal = false">
      <div class="modal">
        <div class="modal-header">
          <div>
            <h2>新建独立工作区</h2>
            <p>创建隔离的监控分组与专属公开状态页</p>
          </div>
          <button class="close-button" @click="showWorkspaceModal = false">×</button>
        </div>

        <form @submit.prevent="createNewWorkspace">
          <label for="ws-name">工作区名称</label>
          <input
            id="ws-name"
            v-model="newWsName"
            placeholder="例如：比赛演示组 / 客户项目 A"
            required
          />

          <label for="ws-key">访问口令（可选，留空则无需口令）</label>
          <input
            id="ws-key"
            v-model="newWsKey"
            placeholder="设置后切换该工作区需输入此口令"
          />

          <label for="ws-slug">公开状态页短链接标识（可选，英文字母或数字）</label>
          <input
            id="ws-slug"
            v-model="newWsSlug"
            placeholder="例如：demo-team"
          />

          <div class="modal-actions">
            <button type="button" class="secondary-button" @click="showWorkspaceModal = false">
              取消
            </button>
            <button type="submit" class="primary-button" :disabled="loading">
              {{ loading ? '创建中…' : '创建工作区' }}
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- 添加网站监测弹窗 -->
    <div v-if="showAddModal" class="modal-overlay" @click.self="showAddModal = false">
      <div class="modal">
        <div class="modal-header">
          <div>
            <h2>添加监测目标</h2>
            <p>将添加到当前工作区：{{ currentWorkspace.name }}</p>
          </div>
          <button class="close-button" @click="showAddModal = false">×</button>
        </div>

        <div style="display:flex;gap:6px;flex-wrap:wrap;margin-bottom:12px">
          <button
            v-for="preset in demoPresets"
            :key="preset.url"
            type="button"
            class="text-button"
            @click="applyPreset(preset)"
          >
            + 填入 {{ preset.name }}
          </button>
        </div>

        <form @submit.prevent="addMonitor">
          <label for="monitor-name">网站名称</label>
          <input
            id="monitor-name"
            v-model="newName"
            placeholder="例如：公司官方网站"
            required
          />

          <label for="monitor-url">网站 URL</label>
          <input
            id="monitor-url"
            v-model="newUrl"
            placeholder="https://example.com"
            required
          />

          <p class="form-hint">
            添加后将保存到当前工作区，并自动执行首次网络检测。
          </p>

          <div class="modal-actions">
            <button type="button" class="secondary-button" @click="showAddModal = false">
              取消
            </button>
            <button type="submit" class="primary-button" :disabled="loading">
              {{ loading ? '处理中…' : '添加并检测' }}
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- 添加 API 监测弹窗 -->
    <div v-if="showAddApiModal" class="modal-overlay" @click.self="showAddApiModal = false">
      <div class="modal">
        <div class="modal-header">
          <div>
            <h2>添加 API 监测</h2>
            <p>校验接口状态码与可选响应关键字</p>
          </div>
          <button class="close-button" @click="showAddApiModal = false">×</button>
        </div>

        <form @submit.prevent="addApiMonitor">
          <label for="api-name">接口名称</label>
          <input
            id="api-name"
            v-model="apiName"
            placeholder="例如：WebGuard 健康检查接口"
            required
          />

          <label for="api-url">接口 URL</label>
          <input
            id="api-url"
            v-model="apiUrl"
            placeholder="https://webguard-api.nanjiang958.workers.dev/api/health"
            required
          />

          <label for="api-method">请求方式</label>
          <select id="api-method" v-model="apiMethod">
            <option value="GET">GET</option>
            <option value="POST">POST</option>
            <option value="HEAD">HEAD</option>
          </select>

          <label for="api-status">期望 HTTP 状态码</label>
          <input
            id="api-status"
            v-model="apiExpectedStatus"
            type="number"
            min="100"
            max="599"
            required
          />

          <label for="api-keyword">响应关键字校验（可选）</label>
          <input
            id="api-keyword"
            v-model="apiKeyword"
            placeholder="例如：running"
          />

          <div class="modal-actions">
            <button type="button" class="secondary-button" @click="showAddApiModal = false">
              取消
            </button>
            <button type="submit" class="primary-button" :disabled="loading">
              {{ loading ? '保存中…' : '保存并检测' }}
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- 添加 SSL 证书监测弹窗 -->
    <div v-if="showAddSslModal" class="modal-overlay" @click.self="showAddSslModal = false">
      <div class="modal">
        <div class="modal-header">
          <div>
            <h2>添加 SSL 证书监测</h2>
            <p>检查 HTTPS 连通性与证书有效期剩余天数</p>
          </div>
          <button class="close-button" @click="showAddSslModal = false">×</button>
        </div>

        <form @submit.prevent="addSslMonitor">
          <label for="ssl-name">监测名称</label>
          <input
            id="ssl-name"
            v-model="sslName"
            placeholder="例如：主站域名证书"
            required
          />

          <label for="ssl-domain">域名</label>
          <input
            id="ssl-domain"
            v-model="sslDomain"
            placeholder="例如：webguard-9rb.pages.dev"
            required
          />

          <div class="modal-actions">
            <button type="button" class="secondary-button" @click="showAddSslModal = false">
              取消
            </button>
            <button type="submit" class="primary-button" :disabled="loading">
              {{ loading ? '检查中…' : '添加并检查' }}
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- 检测历史记录弹窗 -->
    <div
      v-if="showHistoryModal"
      class="modal-overlay"
      @click.self="showHistoryModal = false"
    >
      <div class="modal" style="width:min(100%,820px);max-height:85vh;overflow:auto">
        <div class="modal-header">
          <div>
            <h2>检测历史记录与智能解读</h2>
            <p>{{ selectedMonitor?.name }} · {{ selectedMonitor?.url }}</p>
          </div>
          <button class="close-button" @click="showHistoryModal = false">×</button>
        </div>

        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>检测时间</th>
                <th>检测结果</th>
                <th>HTTP 状态码</th>
                <th>响应时间</th>
                <th>错误信息 / 智能解读</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="record in historyRecords" :key="record.id">
                <td>{{ formatTime(record.checkedAt) }}</td>
                <td>
                  <span
                    class="status-pill"
                    :class="record.available ? 'status-ok' : 'status-pending'"
                  >
                    {{ record.available ? '正常' : '异常' }}
                  </span>
                </td>
                <td>{{ record.statusCode ?? '--' }}</td>
                <td>{{ record.latencyMs == null ? '--' : `${record.latencyMs} ms` }}</td>
                <td>
                  <div>{{ record.error || '--' }}</div>
                  <div v-if="!record.available" class="target-url" style="color:#4a5568;margin-top:3px">
                    {{ diagnoseIssue(record.error, record.statusCode, 'down') }}
                  </div>
                </td>
              </tr>
              <tr v-if="!historyRecords.length">
                <td colspan="5" style="text-align:center;color:#9ba5b4;padding:25px">
                  暂无历史记录
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="modal-actions" style="margin-top:20px">
          <button class="secondary-button" @click="showHistoryModal = false">
            关闭
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
