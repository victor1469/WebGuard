<script setup>
import { computed, onMounted, ref } from 'vue'

const API_BASE = 'https://webguard-api.nanjiang958.workers.dev'

const activeNav = ref('总览')
const alertFilter = ref('all')
const showAddModal = ref(false)
const showHistoryModal = ref(false)
const newUrl = ref('')
const newName = ref('')
const notice = ref('')
const loading = ref(false)
const monitors = ref([])
const alerts = ref([])
const historyRecords = ref([])
const selectedMonitor = ref(null)
const busyIds = ref([])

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

async function apiRequest(path, options = {}) {
  const response = await fetch(`${API_BASE}${path}`, {
    ...options,
    headers: {
      ...(options.body ? { 'Content-Type': 'application/json' } : {}),
      ...options.headers
    }
  })

  let data
  try {
    data = await response.json()
  } catch {
    throw new Error(`服务器返回了无法解析的数据（HTTP ${response.status}）`)
  }

  if (!response.ok || data.success === false) {
    throw new Error(data.error || data.message || `请求失败：HTTP ${response.status}`)
  }

  return data
}

async function loadMonitors(showMessage = false) {
  loading.value = true

  try {
    const data = await apiRequest('/api/monitors')
    monitors.value = (data.monitors || []).map(formatMonitor)

    if (showMessage) {
      notice.value = `已从数据库加载 ${monitors.value.length} 个监测目标`
    }
  } catch (error) {
    notice.value = `读取监测列表失败：${error.message}`
  } finally {
    loading.value = false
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
        : `检测完成：${item.name} 无法访问`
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
  await Promise.all([loadMonitors(true), loadAlerts(false)])
}

function selectNav(name) {
  activeNav.value = name

  if (name === '异常记录') {
    loadAlerts(true)
  } else if (name === '网站监测') {
    loadMonitors(true)
  } else if (!['总览', '系统设置'].includes(name)) {
    notice.value = `${name}模块尚未接入，后续继续开发`
  } else {
    notice.value = ''
  }
}

onMounted(() => {
  loadMonitors()
  loadAlerts()
})
</script>

<template>
  <div class="app-shell">
    <aside class="sidebar">
      <div class="brand">
        <div class="brand-mark">W</div>
        <div>
          <div class="brand-name">WebGuard</div>
          <div class="brand-subtitle">MONITORING PLATFORM</div>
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
            <strong>数据库连接正常</strong>
            <span>Cloudflare D1 · WebGuard API</span>
          </div>
        </div>
        <div class="sidebar-footer">WebGuard · Version 1.3</div>
      </div>
    </aside>

    <main class="main-content">
      <header class="topbar">
        <div class="breadcrumb">
          <span>工作空间</span>
          <span class="breadcrumb-separator">/</span>
          <strong>{{ activeNav }}</strong>
        </div>

        <div class="topbar-right">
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
            <div class="eyebrow">WEBSITE OPERATIONS CENTER</div>
            <h1>
              {{
                activeNav === '异常记录'
                  ? '异常与告警记录'
                  : activeNav === '网站监测'
                    ? '网站监测管理'
                    : activeNav === '系统设置'
                      ? '系统与告警配置'
                      : '监测总览'
              }}
            </h1>
            <p>
              {{
                activeNav === '异常记录'
                  ? '查看网站宕机、恢复事件以及邮件告警发送状态。'
                  : activeNav === '网站监测'
                    ? '集中管理全部监测站点，支持手动检测、查看历史与删除。'
                    : activeNav === '系统设置'
                      ? '查看当前零成本运行架构、定时巡检周期与邮件通知说明。'
                      : '集中查看网站运行状态，及时发现潜在服务异常。'
              }}
            </p>
          </div>

          <div style="display:flex;gap:10px;flex-wrap:wrap">
            <button class="secondary-button" @click="refreshAll" :disabled="loading">
              {{ loading ? '加载中…' : '↻ 刷新数据' }}
            </button>
            <button class="primary-button" @click="showAddModal = true">
              <span>＋</span>
              添加监测目标
            </button>
          </div>
        </section>

        <div v-if="notice" class="notice">
          <span>{{ notice }}</span>
          <button @click="notice = ''">×</button>
        </div>

        <template v-if="activeNav === '异常记录'">
          <article class="panel monitor-panel">
            <div class="panel-header">
              <div>
                <h2>告警事件明细</h2>
                <p>来自 Cloudflare D1 · monitor_alerts 表（最新 50 条）</p>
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
                    <th>说明 / 错误</th>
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
                      暂无符合条件的告警记录
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </article>
        </template>

        <template v-else-if="activeNav === '网站监测'">
          <article class="panel monitor-panel">
            <div class="panel-header">
              <div>
                <h2>全部监测目标</h2>
                <p>共 {{ monitors.length }} 个已登记目标</p>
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
                      {{ loading ? '正在读取数据库…' : '暂无监测目标，请点击右上角添加' }}
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </article>
        </template>

        <template v-else-if="activeNav === '系统设置'">
          <article class="panel monitor-panel">
            <div class="panel-header">
              <div>
                <h2>运行策略与零成本架构说明</h2>
                <p>当前配置由 Cloudflare Worker 环境变量与 Cron Trigger 托管</p>
              </div>
            </div>

            <div class="table-wrap">
              <table>
                <tbody>
                  <tr>
                    <td><strong>自动巡检频率</strong></td>
                    <td>每 5 分钟执行一次（Cron: */5 * * * *）</td>
                  </tr>
                  <tr>
                    <td><strong>告警通知机制</strong></td>
                    <td>状态发生“异常”或“恢复”时触发邮件发送（仅状态跃迁时发信）</td>
                  </tr>
                  <tr>
                    <td><strong>后端与数据库</strong></td>
                    <td>Cloudflare Workers + Cloudflare D1（免费额度内运行）</td>
                  </tr>
                  <tr>
                    <td><strong>前端托管</strong></td>
                    <td>Cloudflare Pages（webguard-9rb.pages.dev）</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </article>
        </template>

        <template v-else>
          <section class="stats-grid">
            <article class="stat-card">
              <div class="stat-top">
                <span>监测目标</span>
                <span class="stat-icon blue">◎</span>
              </div>
              <div class="stat-number">{{ monitors.length }}</div>
              <div class="stat-foot">数据库中登记的监测目标</div>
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
                  <p>数据来自 Cloudflare D1 数据库</p>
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
                        {{ loading ? '正在读取数据库…' : '暂无监测目标，请点击右上角添加' }}
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>

              <div class="panel-note">
                <span>ⓘ</span>
                网站状态、响应时间和监测目标均来自实际 API 与数据库。
              </div>
            </article>

            <article class="panel event-panel">
              <div class="panel-header">
                <div>
                  <h2>近期事件</h2>
                  <p>根据告警记录与检测结果生成</p>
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
                  <h2>性能概览</h2>
                  <p>响应时间统计功能将在下一阶段接入</p>
                </div>
                <span class="period-label">实时数据</span>
              </div>

              <div class="ssl-empty">
                <div class="ssl-shield">↗</div>
                <strong>当前平均响应时间：{{ averageLatency }}{{ averageLatency === '--' ? '' : ' ms' }}</strong>
                <span>目前展示各监测目标最近一次检测结果，历史趋势图将在后续版本中接入。</span>
              </div>
            </article>

            <article class="panel ssl-panel">
              <div class="panel-header">
                <div>
                  <h2>SSL 证书状态</h2>
                  <p>证书有效期监测模块</p>
                </div>
                <span class="ssl-icon">◇</span>
              </div>

              <div class="ssl-empty">
                <div class="ssl-shield">✓</div>
                <strong>等待接入证书检测</strong>
                <span>接入监测服务后，将展示证书有效期及到期提醒。</span>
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

    <div v-if="showAddModal" class="modal-overlay" @click.self="showAddModal = false">
      <div class="modal">
        <div class="modal-header">
          <div>
            <h2>添加监测目标</h2>
            <p>登记需要监测的网站地址</p>
          </div>
          <button class="close-button" @click="showAddModal = false">×</button>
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
            添加后将保存到云端数据库，并自动执行首次网络检测。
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

    <div
      v-if="showHistoryModal"
      class="modal-overlay"
      @click.self="showHistoryModal = false"
    >
      <div class="modal" style="width:min(100%,760px);max-height:85vh;overflow:auto">
        <div class="modal-header">
          <div>
            <h2>检测历史记录</h2>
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
                <th>错误信息</th>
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
                <td>{{ record.error || '--' }}</td>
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
