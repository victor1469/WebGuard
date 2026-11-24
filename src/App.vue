

<script setup>
import { computed, ref } from 'vue'

const API_BASE = 'https://webguard-api.nanjiang958.workers.dev'

const activeNav = ref('总览')
const showAddModal = ref(false)
const newUrl = ref('')
const newName = ref('')
const notice = ref('')

const navItems = [
  { name: '总览', icon: '▦' },
  { name: '网站监测', icon: '◎' },
  { name: 'API 监测', icon: '⌘' },
  { name: 'SSL 证书', icon: '◇' },
  { name: '异常记录', icon: '◷' },
  { name: '系统设置', icon: '⚙' }
]

// 不再使用虚构网站和虚构检测数据
const monitors = ref([])
const events = ref([])

const onlineCount = computed(
  () => monitors.value.filter(item => item.status === '正常').length
)

const failedCount = computed(
  () => monitors.value.filter(item => item.status === '异常').length
)

const averageLatency = computed(() => {
  const values = monitors.value
    .filter(item => item.status === '正常' && typeof item.latencyMs === 'number')
    .map(item => item.latencyMs)

  if (!values.length) return '--'

  return Math.round(
    values.reduce((sum, value) => sum + value, 0) / values.length
  )
})

function addEvent(type, title, detail) {
  events.value.unshift({
    type,
    title,
    detail,
    time: new Date().toLocaleTimeString('zh-CN', {
      hour12: false
    })
  })

  events.value = events.value.slice(0, 10)
}

// 调用 Cloudflare Worker，检测目标网站
async function checkMonitor(item) {
  item.checking = true
  item.status = '检测中'

  try {
    const response = await fetch(`${API_BASE}/api/check`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        url: item.url
      })
    })

    const data = await response.json()

    if (!response.ok || !data.success) {
      throw new Error(data.error || `API 请求失败：${response.status}`)
    }

    item.status = data.available ? '正常' : '异常'
    item.latencyMs = typeof data.latencyMs === 'number'
      ? data.latencyMs
      : null
    item.latency = item.latencyMs === null
      ? '--'
      : `${item.latencyMs} ms`
    item.statusCode = data.statusCode ?? '--'
    item.lastChecked = data.checkedAt || new Date().toISOString()
    item.error = data.error || ''

    if (data.available) {
      addEvent(
        'success',
        '网站检测正常',
        `${item.name} · HTTP ${item.statusCode} · ${item.latency}`
      )
    } else {
      addEvent(
        'warning',
        '网站无法正常访问',
        `${item.name} · ${item.error || `HTTP ${item.statusCode}`}`
      )
    }

    notice.value = data.available
      ? `${item.name} 检测完成，网站运行正常。`
      : `${item.name} 检测完成，网站当前无法正常访问。`

  } catch (error) {
    item.status = '异常'
    item.latency = '--'
    item.latencyMs = null
    item.error = error.message

    addEvent(
      'warning',
      '检测请求失败',
      `${item.name} · ${error.message}`
    )

    notice.value = `检测失败：${error.message}`

  } finally {
    item.checking = false
  }
}

// 添加目标后立即进行首次检测
async function addMonitor() {
  const url = newUrl.value.trim()
  const name = newName.value.trim()

  if (!url || !name) {
    notice.value = '请填写网站名称和网址'
    return
  }

  let parsed

  try {
    parsed = new URL(url)

    if (!['http:', 'https:'].includes(parsed.protocol)) {
      notice.value = '网址必须使用 HTTP 或 HTTPS'
      return
    }
  } catch {
    notice.value = '请输入有效的网址，例如 https://example.com'
    return
  }

  const normalizedUrl = parsed.toString()

  if (monitors.value.some(item => item.url === normalizedUrl)) {
    notice.value = '这个网站已经添加过了'
    return
  }

  const item = {
    name,
    url: normalizedUrl,
    status: '待检测',
    latency: '--',
    latencyMs: null,
    statusCode: '--',
    uptime: '--',
    checking: false,
    error: ''
  }

  monitors.value.unshift(item)

  newName.value = ''
  newUrl.value = ''
  showAddModal.value = false

  notice.value = `已添加 ${name}，正在进行首次检测……`

  await checkMonitor(item)
}

function selectNav(name) {
  activeNav.value = name

  if (name !== '总览') {
    notice.value = `${name}模块将在后续版本逐步开放`
  } else {
    notice.value = ''
  }
}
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
          <span v-if="item.name === '异常记录'" class="nav-count">2</span>
        </button>
      </nav>

      <div class="sidebar-bottom">
        <div class="system-card">
          <div class="system-dot"></div>
          <div>
            <strong>系统演示模式</strong>
            <span>真实监测尚未接入</span>
          </div>
        </div>
        <div class="sidebar-footer">WebGuard · Version 1.0</div>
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
            DEMO
          </span>
          <div class="avatar">WG</div>
        </div>
      </header>

      <div class="page-container">
        <section class="welcome-section">
          <div>
            <div class="eyebrow">WEBSITE OPERATIONS CENTER</div>
            <h1>监测总览</h1>
            <p>集中查看网站运行状态，及时发现潜在服务异常。</p>
          </div>
          <button class="primary-button" @click="showAddModal = true">
            <span>＋</span>
            添加监测目标
          </button>
        </section>

        <div v-if="notice" class="notice">
          <span>{{ notice }}</span>
          <button @click="notice = ''">×</button>
        </div>

        <section class="stats-grid">
          <article class="stat-card">
            <div class="stat-top">
              <span>监测目标</span>
              <span class="stat-icon blue">◎</span>
            </div>
            <div class="stat-number">{{ monitors.length }}</div>
            <div class="stat-foot">当前登记的监测目标</div>
          </article>

          <article class="stat-card">
            <div class="stat-top">
              <span>运行正常</span>
              <span class="stat-icon green">✓</span>
            </div>
            <div class="stat-number">{{ onlineCount }}</div>
            <div class="stat-foot">当前实时检测正常的网站数量</div>
          </article>

          <article class="stat-card">
            <div class="stat-top">
              <span>平均响应时间</span>
              <span class="stat-icon purple">◷</span>
            </div>
            <div class="stat-number">
              {{ averageLatency }}<span v-if="averageLatency !== '--'" class="unit">ms</span>
            </div>
            <div class="stat-foot">示例统计数据</div>
          </article>

          <article class="stat-card">
            <div class="stat-top">
              <span>异常目标</span>
              <span class="stat-icon orange">↗</span>
            </div>
            <div class="stat-number">{{ failedCount }}</div>
            <div class="stat-foot">示例统计数据</div>
          </article>
        </section>

        <section class="content-grid">
          <article class="panel monitor-panel">
            <div class="panel-header">
              <div>
                <h2>网站监测目标</h2>
                <p>已登记的网站与服务</p>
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
                    <th>可用率</th>
                    <th>操作</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="item in monitors" :key="item.url">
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
                    <td class="numeric">{{ item.uptime }}</td>
                    <td>
                      <button
                        class="text-button"
                        :disabled="item.checking"
                        @click="checkMonitor(item)"
                      >
                        {{ item.checking ? '检测中...' : '重新检测' }}
                      </button>
                    </td>
                  </tr>
                  <tr v-if="monitors.length === 0">
                    <td colspan="5" style="text-align: center; color: #9ba5b4; padding: 30px;">
                      暂无监测目标，请点击右上角添加监测目标
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>

            <div class="panel-note">
              <span>ⓘ</span>
              网站状态由 WebGuard API 实时检测；目前尚未保存历史记录。
            </div>
          </article>

          <article class="panel event-panel">
            <div class="panel-header">
              <div>
                <h2>近期事件</h2>
                <p>系统运行动态示例</p>
              </div>
              <span class="event-total">{{ events.length }} 条</span>
            </div>

            <div class="event-list">
              <div v-for="event in events" :key="event.time" class="event-item">
                <div class="event-marker" :class="event.type">
                  {{ event.type === 'success' ? '✓' : '!' }}
                </div>
                <div class="event-body">
                  <strong>{{ event.title }}</strong>
                  <span>{{ event.detail }}</span>
                  <time>{{ event.time }}</time>
                </div>
              </div>
            </div>
          </article>
        </section>

        <section class="bottom-grid">
          <article class="panel performance-panel">
            <div class="panel-header">
              <div>
                <h2>性能概览</h2>
                <p>网站响应时间趋势展示区域</p>
              </div>
              <span class="period-label">最近 7 天</span>
            </div>
            <div class="chart-placeholder">
              <div class="chart-bars">
                <div
                  v-for="(height, index) in [42, 58, 47, 72, 55, 84, 62]"
                  :key="index"
                  class="chart-bar"
                  :style="{ height: height + '%' }"
                ></div>
              </div>
              <div class="chart-labels">
                <span>周一</span><span>周二</span><span>周三</span>
                <span>周四</span><span>周五</span><span>周六</span><span>周日</span>
              </div>
            </div>
            <div class="chart-disclaimer">示意图，不代表真实采集的性能数据。</div>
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
          />

          <label for="monitor-url">网站 URL</label>
          <input
            id="monitor-url"
            v-model="newUrl"
            placeholder="https://example.com"
          />

          <p class="form-hint">请填写公开的 HTTP 或 HTTPS 地址。添加后将立即发起首次检测。</p>
          <div class="modal-actions">
            <button type="button" class="secondary-button" @click="showAddModal = false">
              取消
            </button>
            <button type="submit" class="primary-button">添加目标</button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>
