const ALLOWED_ORIGIN = "https://webguard-9rb.pages.dev";
const TIMEOUT_MS = 8000;
const SSL_CT_TIMEOUT_MS = 4000;
const MAX_BODY_SIZE = 4096;
const MAX_MONITORS_PER_WORKSPACE = 20;
const MAX_WORKSPACES = 10;
const RETENTION_DAYS = 7;
const MANUAL_CHECK_COOLDOWN_MS = 15000;

function corsHeaders(origin = "") {
  const headers = {
    "Access-Control-Allow-Methods": "GET, POST, PATCH, DELETE, OPTIONS",
    "Access-Control-Allow-Headers": "Content-Type, X-Workspace-Id, X-Workspace-Key",
    "Access-Control-Max-Age": "86400",
    "Vary": "Origin"
  };

  if (origin === ALLOWED_ORIGIN) {
    headers["Access-Control-Allow-Origin"] = ALLOWED_ORIGIN;
  }

  return headers;
}

function json(data, status = 200, origin = "") {
  return new Response(JSON.stringify(data), {
    status,
    headers: {
      "Content-Type": "application/json; charset=utf-8",
      "Cache-Control": "no-store",
      "X-Content-Type-Options": "nosniff",
      ...corsHeaders(origin)
    }
  });
}

function validateTarget(value) {
  if (typeof value !== "string" || value.length > 2000) {
    return { error: "A valid URL is required" };
  }

  let url;
  try {
    url = new URL(value);
  } catch {
    return { error: "Invalid URL" };
  }

  if (!["http:", "https:"].includes(url.protocol)) {
    return { error: "Only HTTP and HTTPS are allowed" };
  }

  if (url.username || url.password) {
    return { error: "URL credentials are not allowed" };
  }

  const hostname = url.hostname.toLowerCase();
  if (
    !hostname ||
    hostname === "localhost" ||
    hostname.endsWith(".localhost") ||
    hostname.endsWith(".local") ||
    hostname.endsWith(".internal") ||
    hostname.endsWith(".home.arpa") ||
    hostname.includes(":") ||
    /^\d{1,3}(\.\d{1,3}){3}$/.test(hostname)
  ) {
    return { error: "Private or IP-based targets are not allowed" };
  }

  if (
    (url.protocol === "http:" && url.port && url.port !== "80") ||
    (url.protocol === "https:" && url.port && url.port !== "443")
  ) {
    return { error: "Only standard HTTP/HTTPS ports are allowed" };
  }

  url.hash = "";
  return { url };
}

function normalizeDomain(rawInput) {
  if (typeof rawInput !== "string" || !rawInput.trim() || rawInput.length > 253) {
    return { error: "请输入有效的域名，例如 example.com" };
  }

  let candidate = rawInput.trim().toLowerCase();
  if (!candidate.startsWith("http://") && !candidate.startsWith("https://")) {
    candidate = `https://${candidate}`;
  }

  let parsed;
  try {
    parsed = new URL(candidate);
  } catch {
    return { error: "域名格式无效" };
  }

  const hostname = parsed.hostname.toLowerCase();
  if (
    !hostname ||
    !hostname.includes(".") ||
    hostname === "localhost" ||
    hostname.endsWith(".localhost") ||
    hostname.endsWith(".local") ||
    hostname.endsWith(".internal") ||
    /^\d{1,3}(\.\d{1,3}){3}$/.test(hostname)
  ) {
    return { error: "仅支持公网域名进行 SSL 证书监测" };
  }

  return { domain: hostname };
}

async function readJson(request) {
  const contentLength = Number(request.headers.get("Content-Length") || 0);
  if (contentLength > MAX_BODY_SIZE) {
    return { error: "Request too large", status: 413 };
  }

  const text = await request.text();
  if (text.length > MAX_BODY_SIZE) {
    return { error: "Request too large", status: 413 };
  }

  try {
    return { data: JSON.parse(text) };
  } catch {
    return { error: "Invalid JSON", status: 400 };
  }
}

function makeId() {
  return crypto.randomUUID();
}

function sanitizeSlug(raw) {
  if (typeof raw !== "string") return "";
  return raw
    .trim()
    .toLowerCase()
    .replace(/[^a-z0-9-_]/g, "-")
    .replace(/-+/g, "-")
    .replace(/^-|-$/g, "")
    .slice(0, 40);
}

function formatWorkspace(row) {
  return {
    id: row.id,
    name: row.name,
    publicSlug: row.public_slug || row.id,
    requiresKey: Boolean(row.access_key),
    createdAt: row.created_at
  };
}

function formatMonitor(row) {
  return {
    id: row.id,
    workspaceId: row.workspace_id || "default",
    name: row.name,
    url: row.url,
    paused: Boolean(row.paused),
    status: row.status,
    latencyMs: row.latency_ms,
    statusCode: row.status_code,
    lastCheckedAt: row.last_checked_at,
    error: row.error,
    createdAt: row.created_at,
    updatedAt: row.updated_at
  };
}

function formatApiMonitor(row) {
  return {
    id: row.id,
    workspaceId: row.workspace_id || "default",
    name: row.name,
    url: row.url,
    method: row.method || "GET",
    expectedStatus: Number(row.expected_status || 200),
    keyword: row.keyword || "",
    paused: Boolean(row.paused),
    status: row.status,
    latencyMs: row.latency_ms,
    statusCode: row.status_code,
    lastCheckedAt: row.last_checked_at,
    error: row.error,
    createdAt: row.created_at,
    updatedAt: row.updated_at
  };
}

function formatSslMonitor(row) {
  return {
    id: row.id,
    workspaceId: row.workspace_id || "default",
    name: row.name,
    domain: row.domain,
    paused: Boolean(row.paused),
    status: row.status,
    daysRemaining: row.days_remaining,
    issuer: row.issuer || "--",
    expiresAt: row.expires_at,
    lastCheckedAt: row.last_checked_at,
    error: row.error,
    createdAt: row.created_at,
    updatedAt: row.updated_at
  };
}

function formatRecord(row) {
  return {
    id: row.id,
    monitorId: row.monitor_id,
    available: Boolean(row.available),
    statusCode: row.status_code,
    latencyMs: row.latency_ms,
    error: row.error,
    checkedAt: row.checked_at
  };
}

function formatAlert(row) {
  return {
    id: row.id,
    monitorId: row.monitor_id,
    monitorName: row.monitor_name || "未命名站点",
    monitorUrl: row.monitor_url || "",
    eventType: row.event_type,
    message: row.message,
    statusCode: row.status_code,
    error: row.error,
    createdAt: row.created_at,
    resolvedAt: row.resolved_at,
    emailStatus: row.email_status,
    emailError: row.email_error,
    emailSentAt: row.email_sent_at
  };
}

async function resolveWorkspace(request, env) {
  const workspaceId = (request.headers.get("X-Workspace-Id") || "default").trim() || "default";
  const providedKey = (request.headers.get("X-Workspace-Key") || "").trim();

  if (workspaceId.length > 80 || providedKey.length > 80) {
    return { error: "工作区参数长度超出限制", status: 400 };
  }

  const workspace = await env.DB.prepare(`
    SELECT * FROM workspaces WHERE id = ?
  `).bind(workspaceId).first();

  if (!workspace) {
    return { error: "工作区不存在", status: 404 };
  }

  if (workspace.access_key && workspace.access_key !== providedKey) {
    return { error: "工作区访问口令错误或未提供", status: 401 };
  }

  return { workspace };
}

async function probeUrl(targetUrl) {
  const controller = new AbortController();
  const timer = setTimeout(() => controller.abort(), TIMEOUT_MS);
  const start = Date.now();

  let available = false;
  let statusCode = null;
  let statusText = "";
  let errorMessage = null;

  try {
    const response = await fetch(targetUrl, {
      method: "GET",
      redirect: "manual",
      signal: controller.signal,
      headers: {
        "User-Agent": "WebGuard-Monitor/1.0",
        "Accept": "text/html,application/json,*/*"
      }
    });

    statusCode = response.status;
    statusText = response.statusText;
    available = statusCode >= 200 && statusCode < 400;

    try {
      await response.body?.cancel();
    } catch {
      // ignore
    }

    if (!available) {
      errorMessage = `HTTP ${statusCode}`;
    }
  } catch {
    available = false;
    errorMessage = controller.signal.aborted
      ? "Request timed out"
      : "Unable to connect to target website";
  } finally {
    clearTimeout(timer);
  }

  return {
    available,
    statusCode,
    statusText,
    errorMessage,
    latencyMs: Date.now() - start,
    checkedAt: new Date().toISOString()
  };
}

async function probeApiEndpoint(apiMonitor) {
  const method = ["GET", "POST", "HEAD"].includes((apiMonitor.method || "GET").toUpperCase())
    ? apiMonitor.method.toUpperCase()
    : "GET";
  const expectedStatus = Number(apiMonitor.expected_status || apiMonitor.expectedStatus || 200);
  const keyword = typeof apiMonitor.keyword === "string" ? apiMonitor.keyword.trim() : "";

  const controller = new AbortController();
  const timer = setTimeout(() => controller.abort(), TIMEOUT_MS);
  const start = Date.now();

  let available = false;
  let statusCode = null;
  let errorMessage = null;

  try {
    const fetchOpts = {
      method,
      signal: controller.signal,
      headers: {
        "User-Agent": "WebGuard-API-Monitor/1.0",
        "Accept": "application/json,text/plain,*/*"
      }
    };

    if (method === "POST") {
      fetchOpts.headers["Content-Type"] = "application/json";
      fetchOpts.body = JSON.stringify({ ping: "webguard" });
    }

    const response = await fetch(apiMonitor.url, fetchOpts);
    statusCode = response.status;

    let bodyText = "";
    if (method !== "HEAD") {
      try {
        bodyText = (await response.text()).slice(0, 65536);
      } catch {
        bodyText = "";
      }
    }

    if (statusCode !== expectedStatus) {
      available = false;
      errorMessage = `期望 HTTP ${expectedStatus}，实际返回 HTTP ${statusCode}`;
    } else if (keyword && !bodyText.includes(keyword)) {
      available = false;
      errorMessage = `响应内容未包含关键字「${keyword}」`;
    } else {
      available = true;
      errorMessage = null;
    }
  } catch {
    available = false;
    errorMessage = controller.signal.aborted
      ? "Request timed out"
      : "API 请求连接失败";
  } finally {
    clearTimeout(timer);
  }

  return {
    available,
    statusCode,
    errorMessage,
    latencyMs: Date.now() - start,
    checkedAt: new Date().toISOString()
  };
}

async function probeSslDomain(domain) {
  const checkedAt = new Date().toISOString();
  const httpsUrl = `https://${domain}`;

  const httpsController = new AbortController();
  const httpsTimer = setTimeout(() => httpsController.abort(), TIMEOUT_MS);
  let httpsReachable = false;
  let httpsError = null;

  try {
    const res = await fetch(httpsUrl, {
      method: "HEAD",
      redirect: "follow",
      signal: httpsController.signal,
      headers: { "User-Agent": "WebGuard-SSL-Monitor/1.0" }
    });
    try {
      await res.body?.cancel();
    } catch {
      // ignore
    }
    httpsReachable = true;
  } catch {
    httpsReachable = false;
    httpsError = httpsController.signal.aborted ? "HTTPS 连接超时" : "HTTPS 握手或连接失败";
  } finally {
    clearTimeout(httpsTimer);
  }

  if (!httpsReachable) {
    return {
      status: "异常",
      daysRemaining: null,
      issuer: "--",
      expiresAt: null,
      error: httpsError || "HTTPS 不可达",
      checkedAt
    };
  }

  const ctController = new AbortController();
  const ctTimer = setTimeout(() => ctController.abort(), SSL_CT_TIMEOUT_MS);

  try {
    const ctUrl = `https://crt.sh/?q=${encodeURIComponent(domain)}&output=json`;
    const ctRes = await fetch(ctUrl, {
      signal: ctController.signal,
      headers: { "User-Agent": "WebGuard-SSL-Monitor/1.0" }
    });

    if (!ctRes.ok) {
      return {
        status: "正常",
        daysRemaining: null,
        issuer: "HTTPS 可达（CT 查询暂不可用）",
        expiresAt: null,
        error: null,
        checkedAt
      };
    }

    const list = await ctRes.json();
    if (!Array.isArray(list) || !list.length) {
      return {
        status: "正常",
        daysRemaining: null,
        issuer: "HTTPS 可达",
        expiresAt: null,
        error: null,
        checkedAt
      };
    }

    let latestExpiryMs = 0;
    let chosenIssuer = "签发机构未知";

    for (const item of list) {
      const notAfterStr = item?.not_after;
      if (!notAfterStr) continue;
      const expMs = Date.parse(notAfterStr);
      if (Number.isFinite(expMs) && expMs > latestExpiryMs) {
        latestExpiryMs = expMs;
        chosenIssuer = String(item?.issuer_name || "签发机构未知").slice(0, 80);
      }
    }

    if (!latestExpiryMs) {
      return {
        status: "正常",
        daysRemaining: null,
        issuer: chosenIssuer,
        expiresAt: null,
        error: null,
        checkedAt
      };
    }

    const daysRemaining = Math.floor((latestExpiryMs - Date.now()) / (24 * 60 * 60 * 1000));
    const expiresAt = new Date(latestExpiryMs).toISOString();

    let status = "正常";
    let error = null;
    if (daysRemaining < 0) {
      status = "异常";
      error = `证书已过期 ${Math.abs(daysRemaining)} 天`;
    } else if (daysRemaining <= 14) {
      status = "即将到期";
      error = `证书将在 ${daysRemaining} 天后到期，请及时续签`;
    }

    return {
      status,
      daysRemaining,
      issuer: chosenIssuer,
      expiresAt,
      error,
      checkedAt
    };
  } catch {
    return {
      status: "正常",
      daysRemaining: null,
      issuer: "HTTPS 可达（证书明细查询超时）",
      expiresAt: null,
      error: null,
      checkedAt
    };
  } finally {
    clearTimeout(ctTimer);
  }
}

function buildAlertStatements(env, monitor, probe) {
  const statements = [];
  const prevStatus = monitor.status;
  const nextStatus = probe.available ? "正常" : "异常";

  if (!probe.available && prevStatus !== "异常") {
    const alertId = makeId();
    const message = probe.errorMessage
      ? `${monitor.name} (${monitor.url}) 检测异常：${probe.errorMessage}`
      : `${monitor.name} (${monitor.url}) 检测异常`;

    statements.push(
      env.DB.prepare(`
        INSERT OR IGNORE INTO monitor_alerts (
          id, monitor_id, event_type, message, status_code, error,
          created_at, resolved_at, email_status
        )
        VALUES (?, ?, 'down', ?, ?, ?, ?, NULL, 'pending')
      `).bind(alertId, monitor.id, message, probe.statusCode, probe.errorMessage, probe.checkedAt)
    );
  }

  if (probe.available && prevStatus === "异常") {
    const recoveryId = makeId();
    const message = `${monitor.name} (${monitor.url}) 已恢复正常（HTTP ${probe.statusCode ?? ""}，${probe.latencyMs}ms）`;

    statements.push(
      env.DB.prepare(`
        UPDATE monitor_alerts
        SET resolved_at = ?
        WHERE monitor_id = ? AND event_type = 'down' AND resolved_at IS NULL
      `).bind(probe.checkedAt, monitor.id)
    );

    statements.push(
      env.DB.prepare(`
        INSERT INTO monitor_alerts (
          id, monitor_id, event_type, message, status_code, error,
          created_at, resolved_at, email_status
        )
        VALUES (?, ?, 'recovery', ?, ?, NULL, ?, ?, 'pending')
      `).bind(recoveryId, monitor.id, message, probe.statusCode, probe.checkedAt, probe.checkedAt)
    );
  }

  return { statements, nextStatus };
}

async function persistCheckResult(env, monitor, probe) {
  const { statements: alertStatements, nextStatus } = buildAlertStatements(env, monitor, probe);

  await env.DB.batch([
    env.DB.prepare(`
      INSERT INTO check_records (
        monitor_id, available, status_code, latency_ms, error, checked_at
      )
      VALUES (?, ?, ?, ?, ?, ?)
    `).bind(
      monitor.id,
      probe.available ? 1 : 0,
      probe.statusCode,
      probe.latencyMs,
      probe.errorMessage,
      probe.checkedAt
    ),
    env.DB.prepare(`
      UPDATE monitors
      SET
        status = ?,
        latency_ms = ?,
        status_code = ?,
        last_checked_at = ?,
        error = ?,
        updated_at = ?
      WHERE id = ?
    `).bind(
      nextStatus,
      probe.latencyMs,
      probe.statusCode,
      probe.checkedAt,
      probe.errorMessage,
      probe.checkedAt,
      monitor.id
    ),
    ...alertStatements
  ]);
}

async function persistApiCheckResult(env, apiMon, probe) {
  const nextStatus = probe.available ? "正常" : "异常";
  await env.DB.prepare(`
    UPDATE api_monitors
    SET
      status = ?, latency_ms = ?, status_code = ?,
      last_checked_at = ?, error = ?, updated_at = ?
    WHERE id = ?
  `).bind(
    nextStatus, probe.latencyMs, probe.statusCode,
    probe.checkedAt, probe.errorMessage, probe.checkedAt, apiMon.id
  ).run();
}

async function persistSslCheckResult(env, sslMon, sslRes) {
  await env.DB.prepare(`
    UPDATE ssl_monitors
    SET
      status = ?, days_remaining = ?, issuer = ?, expires_at = ?,
      last_checked_at = ?, error = ?, updated_at = ?
    WHERE id = ?
  `).bind(
    sslRes.status, sslRes.daysRemaining, sslRes.issuer, sslRes.expiresAt,
    sslRes.checkedAt, sslRes.error, sslRes.checkedAt, sslMon.id
  ).run();
}

async function sendAlertEmailViaResend(env, alertRow) {
  const apiKey = env.RESEND_API_KEY;
  const toAddr = env.ALERT_EMAIL_TO;
  const fromAddr = env.ALERT_EMAIL_FROM || "WebGuard <onboarding@resend.dev>";

  if (!apiKey || !toAddr) {
    throw new Error("Missing RESEND_API_KEY or ALERT_EMAIL_TO");
  }

  const isRecovery = alertRow.event_type === "recovery";
  const subject = isRecovery
    ? `[WebGuard 恢复] ${alertRow.monitor_name || alertRow.monitor_id} 已恢复正常`
    : `[WebGuard 告警] ${alertRow.monitor_name || alertRow.monitor_id} 访问异常`;

  const text = [
    `所属工作区：${alertRow.workspace_name || "默认工作区"}`,
    `站点名称：${alertRow.monitor_name || "未命名"}`,
    `监控地址：${alertRow.monitor_url || ""}`,
    `事件类型：${isRecovery ? "recovery（恢复正常）" : "down（访问异常）"}`,
    `事件说明：${alertRow.message}`,
    `HTTP 状态码：${alertRow.status_code ?? "无"}`,
    `错误信息：${alertRow.error ?? "无"}`,
    `触发时间 (UTC)：${alertRow.created_at}`
  ].join("\n");

  const res = await fetch("https://api.resend.com/emails", {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${apiKey}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({ from: fromAddr, to: [toAddr], subject, text })
  });

  if (!res.ok) {
    const errBody = await res.text();
    throw new Error(`Resend HTTP ${res.status}: ${errBody.slice(0, 300)}`);
  }
}

async function dispatchPendingAlerts(env) {
  const pending = await env.DB.prepare(`
    SELECT
      a.id, a.monitor_id, a.event_type, a.message, a.status_code, a.error, a.created_at,
      m.name AS monitor_name, m.url AS monitor_url, w.name AS workspace_name
    FROM monitor_alerts a
    LEFT JOIN monitors m ON m.id = a.monitor_id
    LEFT JOIN workspaces w ON w.id = m.workspace_id
    WHERE a.email_status = 'pending' AND a.event_type IN ('down', 'recovery')
    ORDER BY a.created_at ASC
    LIMIT 20
  `).all();

  const rows = Array.isArray(pending.results) ? pending.results : [];
  for (const row of rows) {
    try {
      await sendAlertEmailViaResend(env, row);
      const sentAt = new Date().toISOString();
      await env.DB.prepare(`
        UPDATE monitor_alerts
        SET email_status = 'sent', email_sent_at = ?, email_error = NULL
        WHERE id = ?
      `).bind(sentAt, row.id).run();
    } catch (err) {
      const errMsg = String(err?.message || err).slice(0, 500);
      await env.DB.prepare(`
        UPDATE monitor_alerts
        SET email_status = 'failed', email_error = ?
        WHERE id = ?
      `).bind(errMsg, row.id).run();
    }
  }
}

async function cleanupOldRecords(env) {
  const cutoffIso = new Date(Date.now() - RETENTION_DAYS * 24 * 60 * 60 * 1000).toISOString();
  await env.DB.prepare(`DELETE FROM check_records WHERE checked_at < ?`).bind(cutoffIso).run();
}

async function healthHandler(origin) {
  return json({
    success: true,
    service: "WebGuard API",
    status: "running",
    database: "connected",
    timestamp: new Date().toISOString()
  }, 200, origin);
}

async function listWorkspaces(env, origin) {
  const result = await env.DB.prepare(`
    SELECT id, name, public_slug, access_key, created_at
    FROM workspaces
    ORDER BY created_at ASC
  `).all();

  return json({
    success: true,
    workspaces: (result.results || []).map(formatWorkspace)
  }, 200, origin);
}

async function createWorkspace(request, env, origin) {
  const countRow = await env.DB.prepare(`SELECT COUNT(*) AS total FROM workspaces`).first();
  if (Number(countRow?.total || 0) >= MAX_WORKSPACES) {
    return json({ error: `当前免费版最多支持创建 ${MAX_WORKSPACES} 个独立工作区` }, 429, origin);
  }

  const parsed = await readJson(request);
  if (parsed.error) {
    return json({ error: parsed.error }, parsed.status, origin);
  }

  const body = parsed.data;
  const name = typeof body.name === "string" ? body.name.trim() : "";
  const accessKey = typeof body.accessKey === "string" ? body.accessKey.trim() : "";
  let slug = sanitizeSlug(body.publicSlug || body.name || "");

  if (!name || name.length > 60) {
    return json({ error: "工作区名称需为 1 到 60 个字符" }, 400, origin);
  }
  if (accessKey.length > 60) {
    return json({ error: "访问口令不能超过 60 个字符" }, 400, origin);
  }
  if (!slug) {
    slug = `ws-${makeId().slice(0, 8)}`;
  }

  const dupSlug = await env.DB.prepare(`SELECT id FROM workspaces WHERE public_slug = ?`).bind(slug).first();
  if (dupSlug) {
    slug = `${slug}-${makeId().slice(0, 4)}`;
  }

  const id = makeId();
  const now = new Date().toISOString();

  await env.DB.prepare(`
    INSERT INTO workspaces (id, name, access_key, public_slug, created_at)
    VALUES (?, ?, ?, ?, ?)
  `).bind(id, name, accessKey, slug, now).run();

  const row = await env.DB.prepare(`SELECT * FROM workspaces WHERE id = ?`).bind(id).first();
  return json({ success: true, workspace: formatWorkspace(row) }, 201, origin);
}

async function getPublicStatus(slug, env, origin) {
  if (!slug || slug.length > 64 || !/^[a-zA-Z0-9_-]+$/.test(slug)) {
    return json({ success: false, error: "公开状态页标识格式无效" }, 400, origin);
  }

  const workspace = await env.DB.prepare(`
    SELECT id, name, public_slug, created_at
    FROM workspaces
    WHERE public_slug = ? OR id = ?
  `).bind(slug, slug).first();

  if (!workspace) {
    return json({ success: false, error: "未找到对应的公开状态页" }, 404, origin);
  }

  const monitorsRes = await env.DB.prepare(`
    SELECT id, name, url, status, latency_ms, status_code, last_checked_at, paused
    FROM monitors
    WHERE workspace_id = ?
    ORDER BY created_at ASC
  `).bind(workspace.id).all();

  const monitors = (monitorsRes.results || []).map(row => ({
    id: row.id,
    name: row.name,
    url: row.url,
    paused: Boolean(row.paused),
    status: row.paused ? "已暂停" : row.status,
    latencyMs: row.latency_ms,
    statusCode: row.status_code,
    lastCheckedAt: row.last_checked_at
  }));

  const apiRes = await env.DB.prepare(`SELECT status FROM api_monitors WHERE workspace_id = ?`).bind(workspace.id).all();
  const sslRes = await env.DB.prepare(`SELECT status FROM ssl_monitors WHERE workspace_id = ?`).bind(workspace.id).all();

  const alertsRes = await env.DB.prepare(`
    SELECT a.id, a.event_type, a.message, a.created_at, a.resolved_at, m.name AS monitor_name
    FROM monitor_alerts a
    INNER JOIN monitors m ON m.id = a.monitor_id
    WHERE m.workspace_id = ?
    ORDER BY a.created_at DESC
    LIMIT 10
  `).bind(workspace.id).all();

  const recentIncidents = (alertsRes.results || []).map(row => ({
    id: row.id,
    monitorName: row.monitor_name,
    eventType: row.event_type,
    message: row.message,
    createdAt: row.created_at,
    resolvedAt: row.resolved_at
  }));

  const activeMonitors = monitors.filter(m => !m.paused);
  const total = activeMonitors.length;
  const healthy = activeMonitors.filter(m => m.status === "正常").length;
  const down = activeMonitors.filter(m => m.status === "异常").length;
  const availabilityRate = total > 0 ? `${((healthy / total) * 100).toFixed(1)}%` : "--";

  return json({
    success: true,
    workspace: {
      name: workspace.name,
      publicSlug: workspace.public_slug || workspace.id
    },
    summary: {
      total,
      healthy,
      down,
      availabilityRate,
      apiCount: (apiRes.results || []).length,
      sslCount: (sslRes.results || []).length,
      overallStatus: down > 0 ? "部分异常" : total > 0 ? "全部正常" : "暂无监控"
    },
    monitors,
    recentIncidents,
    generatedAt: new Date().toISOString()
  }, 200, origin);
}

async function listMonitors(workspace, env, origin) {
  const result = await env.DB.prepare(`
    SELECT * FROM monitors WHERE workspace_id = ? ORDER BY created_at DESC
  `).bind(workspace.id).all();

  return json({
    success: true,
    workspace: formatWorkspace(workspace),
    count: result.results.length,
    monitors: result.results.map(formatMonitor)
  }, 200, origin);
}

async function createMonitor(workspace, request, env, origin) {
  const countRow = await env.DB.prepare(`
    SELECT COUNT(*) AS total FROM monitors WHERE workspace_id = ?
  `).bind(workspace.id).first();

  if (Number(countRow?.total || 0) >= MAX_MONITORS_PER_WORKSPACE) {
    return json({ error: `当前工作区最多支持添加 ${MAX_MONITORS_PER_WORKSPACE} 个监测目标` }, 429, origin);
  }

  const parsed = await readJson(request);
  if (parsed.error) {
    return json({ error: parsed.error }, parsed.status, origin);
  }

  const body = parsed.data;
  const name = typeof body.name === "string" ? body.name.trim() : "";
  if (!name || name.length > 100) {
    return json({ error: "Name must contain 1 to 100 characters" }, 400, origin);
  }

  const target = validateTarget(body.url);
  if (target.error) {
    return json({ error: target.error }, 400, origin);
  }

  const normalizedUrl = target.url.toString();
  const existing = await env.DB.prepare(`
    SELECT id FROM monitors WHERE workspace_id = ? AND url = ?
  `).bind(workspace.id, normalizedUrl).first();

  if (existing) {
    return json({ error: "当前工作区已添加过该网址", monitorId: existing.id }, 409, origin);
  }

  const id = makeId();
  const now = new Date().toISOString();

  await env.DB.prepare(`
    INSERT INTO monitors (id, workspace_id, name, url, paused, status, created_at, updated_at)
    VALUES (?, ?, ?, ?, 0, '待检测', ?, ?)
  `).bind(id, workspace.id, name, normalizedUrl, now, now).run();

  const monitor = await env.DB.prepare(`SELECT * FROM monitors WHERE id = ?`).bind(id).first();
  return json({ success: true, message: "Monitor created", monitor: formatMonitor(monitor) }, 201, origin);
}

async function toggleMonitorPause(workspace, id, env, origin) {
  const existing = await env.DB.prepare(`
    SELECT id, paused FROM monitors WHERE id = ? AND workspace_id = ?
  `).bind(id, workspace.id).first();

  if (!existing) {
    return json({ error: "Monitor not found in current workspace" }, 404, origin);
  }

  const nextPaused = existing.paused ? 0 : 1;
  const now = new Date().toISOString();
  await env.DB.prepare(`
    UPDATE monitors SET paused = ?, updated_at = ? WHERE id = ?
  `).bind(nextPaused, now, id).run();

  const updated = await env.DB.prepare(`SELECT * FROM monitors WHERE id = ?`).bind(id).first();
  return json({ success: true, monitor: formatMonitor(updated) }, 200, origin);
}

async function deleteMonitor(workspace, id, env, origin) {
  const existing = await env.DB.prepare(`
    SELECT id FROM monitors WHERE id = ? AND workspace_id = ?
  `).bind(id, workspace.id).first();

  if (!existing) {
    return json({ error: "Monitor not found in current workspace" }, 404, origin);
  }

  await env.DB.batch([
    env.DB.prepare(`DELETE FROM monitor_alerts WHERE monitor_id = ?`).bind(id),
    env.DB.prepare(`DELETE FROM check_records WHERE monitor_id = ?`).bind(id),
    env.DB.prepare(`DELETE FROM monitors WHERE id = ?`).bind(id)
  ]);

  return json({ success: true, message: "Monitor and its history deleted", id }, 200, origin);
}

async function checkWebsite(workspace, request, env, origin) {
  const parsed = await readJson(request);
  if (parsed.error) {
    return json({ error: parsed.error }, parsed.status, origin);
  }

  const body = parsed.data;
  const target = validateTarget(body.url);
  if (target.error) {
    return json({ error: target.error }, 400, origin);
  }

  const normalizedUrl = target.url.toString();
  let monitor = null;

  if (typeof body.monitorId === "string" && body.monitorId.length <= 100) {
    monitor = await env.DB.prepare(`
      SELECT * FROM monitors WHERE id = ? AND workspace_id = ?
    `).bind(body.monitorId, workspace.id).first();

    if (!monitor) {
      return json({ error: "Monitor not found in current workspace" }, 404, origin);
    }
    if (monitor.url !== normalizedUrl) {
      return json({ error: "Monitor URL does not match" }, 400, origin);
    }
  } else {
    monitor = await env.DB.prepare(`
      SELECT * FROM monitors WHERE workspace_id = ? AND url = ?
    `).bind(workspace.id, normalizedUrl).first();
  }

  if (monitor?.paused) {
    return json({ error: "该监测目标已暂停，请先启用后再检测" }, 400, origin);
  }

  if (monitor?.last_checked_at) {
    const elapsedMs = Date.now() - Date.parse(monitor.last_checked_at);
    if (Number.isFinite(elapsedMs) && elapsedMs >= 0 && elapsedMs < MANUAL_CHECK_COOLDOWN_MS) {
      const waitSec = Math.ceil((MANUAL_CHECK_COOLDOWN_MS - elapsedMs) / 1000);
      return json({ error: `检测过于频繁，请在 ${waitSec} 秒后再试` }, 429, origin);
    }
  }

  const probe = await probeUrl(normalizedUrl);
  if (monitor) {
    await persistCheckResult(env, monitor, probe);
  }

  return json({
    success: true,
    monitorId: monitor?.id || null,
    url: normalizedUrl,
    available: probe.available,
    statusCode: probe.statusCode,
    statusText: probe.statusText,
    latencyMs: probe.latencyMs,
    error: probe.errorMessage,
    savedToHistory: Boolean(monitor),
    checkedAt: probe.checkedAt
  }, 200, origin);
}

async function listApiMonitors(workspace, env, origin) {
  const result = await env.DB.prepare(`
    SELECT * FROM api_monitors WHERE workspace_id = ? ORDER BY created_at DESC
  `).bind(workspace.id).all();

  return json({ success: true, monitors: (result.results || []).map(formatApiMonitor) }, 200, origin);
}

async function createApiMonitor(workspace, request, env, origin) {
  const countRow = await env.DB.prepare(`
    SELECT COUNT(*) AS total FROM api_monitors WHERE workspace_id = ?
  `).bind(workspace.id).first();

  if (Number(countRow?.total || 0) >= MAX_MONITORS_PER_WORKSPACE) {
    return json({ error: `当前工作区最多支持添加 ${MAX_MONITORS_PER_WORKSPACE} 个 API 监测` }, 429, origin);
  }

  const parsed = await readJson(request);
  if (parsed.error) {
    return json({ error: parsed.error }, parsed.status, origin);
  }

  const body = parsed.data;
  const name = typeof body.name === "string" ? body.name.trim() : "";
  const method = ["GET", "POST", "HEAD"].includes(String(body.method || "GET").toUpperCase())
    ? String(body.method || "GET").toUpperCase()
    : "GET";
  const expectedStatus = Number(body.expectedStatus || 200);
  const keyword = typeof body.keyword === "string" ? body.keyword.trim().slice(0, 120) : "";

  if (!name || name.length > 100) {
    return json({ error: "API 名称需为 1 到 100 个字符" }, 400, origin);
  }
  if (!Number.isInteger(expectedStatus) || expectedStatus < 100 || expectedStatus > 599) {
    return json({ error: "期望状态码需为 100 到 599 的整数" }, 400, origin);
  }

  const target = validateTarget(body.url);
  if (target.error) {
    return json({ error: target.error }, 400, origin);
  }

  const id = makeId();
  const now = new Date().toISOString();

  await env.DB.prepare(`
    INSERT INTO api_monitors (
      id, workspace_id, name, url, method, expected_status, keyword,
      paused, status, created_at, updated_at
    )
    VALUES (?, ?, ?, ?, ?, ?, ?, 0, '待检测', ?, ?)
  `).bind(id, workspace.id, name, target.url.toString(), method, expectedStatus, keyword, now, now).run();

  const row = await env.DB.prepare(`SELECT * FROM api_monitors WHERE id = ?`).bind(id).first();
  return json({ success: true, monitor: formatApiMonitor(row) }, 201, origin);
}

async function toggleApiMonitorPause(workspace, id, env, origin) {
  const existing = await env.DB.prepare(`
    SELECT id, paused FROM api_monitors WHERE id = ? AND workspace_id = ?
  `).bind(id, workspace.id).first();

  if (!existing) {
    return json({ error: "API 监测目标不存在" }, 404, origin);
  }

  const nextPaused = existing.paused ? 0 : 1;
  await env.DB.prepare(`
    UPDATE api_monitors SET paused = ?, updated_at = ? WHERE id = ?
  `).bind(nextPaused, new Date().toISOString(), id).run();

  const updated = await env.DB.prepare(`SELECT * FROM api_monitors WHERE id = ?`).bind(id).first();
  return json({ success: true, monitor: formatApiMonitor(updated) }, 200, origin);
}

async function checkApiMonitorItem(workspace, request, env, origin) {
  const parsed = await readJson(request);
  if (parsed.error) {
    return json({ error: parsed.error }, parsed.status, origin);
  }

  const id = typeof parsed.data?.id === "string" ? parsed.data.id.trim() : "";
  if (!id) {
    return json({ error: "缺少 API 监测 ID" }, 400, origin);
  }

  const apiMon = await env.DB.prepare(`
    SELECT * FROM api_monitors WHERE id = ? AND workspace_id = ?
  `).bind(id, workspace.id).first();

  if (!apiMon) {
    return json({ error: "API 监测目标不存在" }, 404, origin);
  }
  if (apiMon.paused) {
    return json({ error: "该 API 监测已暂停，请先启用后再检测" }, 400, origin);
  }

  if (apiMon.last_checked_at) {
    const elapsedMs = Date.now() - Date.parse(apiMon.last_checked_at);
    if (Number.isFinite(elapsedMs) && elapsedMs >= 0 && elapsedMs < MANUAL_CHECK_COOLDOWN_MS) {
      const waitSec = Math.ceil((MANUAL_CHECK_COOLDOWN_MS - elapsedMs) / 1000);
      return json({ error: `检测过于频繁，请在 ${waitSec} 秒后再试` }, 429, origin);
    }
  }

  const probe = await probeApiEndpoint(apiMon);
  await persistApiCheckResult(env, apiMon, probe);

  const updated = await env.DB.prepare(`SELECT * FROM api_monitors WHERE id = ?`).bind(id).first();
  return json({ success: true, available: probe.available, monitor: formatApiMonitor(updated) }, 200, origin);
}

async function deleteApiMonitorItem(workspace, id, env, origin) {
  const existing = await env.DB.prepare(`
    SELECT id FROM api_monitors WHERE id = ? AND workspace_id = ?
  `).bind(id, workspace.id).first();

  if (!existing) {
    return json({ error: "API 监测目标不存在" }, 404, origin);
  }

  await env.DB.prepare(`DELETE FROM api_monitors WHERE id = ?`).bind(id).run();
  return json({ success: true, id }, 200, origin);
}

async function listSslMonitors(workspace, env, origin) {
  const result = await env.DB.prepare(`
    SELECT * FROM ssl_monitors WHERE workspace_id = ? ORDER BY created_at DESC
  `).bind(workspace.id).all();

  return json({ success: true, monitors: (result.results || []).map(formatSslMonitor) }, 200, origin);
}

async function createSslMonitor(workspace, request, env, origin) {
  const countRow = await env.DB.prepare(`
    SELECT COUNT(*) AS total FROM ssl_monitors WHERE workspace_id = ?
  `).bind(workspace.id).first();

  if (Number(countRow?.total || 0) >= MAX_MONITORS_PER_WORKSPACE) {
    return json({ error: `当前工作区最多支持添加 ${MAX_MONITORS_PER_WORKSPACE} 个 SSL 证书监测` }, 429, origin);
  }

  const parsed = await readJson(request);
  if (parsed.error) {
    return json({ error: parsed.error }, parsed.status, origin);
  }

  const body = parsed.data;
  const name = typeof body.name === "string" ? body.name.trim() : "";
  if (!name || name.length > 100) {
    return json({ error: "名称需为 1 到 100 个字符" }, 400, origin);
  }

  const norm = normalizeDomain(body.domain);
  if (norm.error) {
    return json({ error: norm.error }, 400, origin);
  }

  const existing = await env.DB.prepare(`
    SELECT id FROM ssl_monitors WHERE workspace_id = ? AND domain = ?
  `).bind(workspace.id, norm.domain).first();

  if (existing) {
    return json({ error: "当前工作区已添加过该域名" }, 409, origin);
  }

  const id = makeId();
  const now = new Date().toISOString();

  await env.DB.prepare(`
    INSERT INTO ssl_monitors (id, workspace_id, name, domain, paused, status, created_at, updated_at)
    VALUES (?, ?, ?, ?, 0, '待检测', ?, ?)
  `).bind(id, workspace.id, name, norm.domain, now, now).run();

  const row = await env.DB.prepare(`SELECT * FROM ssl_monitors WHERE id = ?`).bind(id).first();
  return json({ success: true, monitor: formatSslMonitor(row) }, 201, origin);
}

async function toggleSslMonitorPause(workspace, id, env, origin) {
  const existing = await env.DB.prepare(`
    SELECT id, paused FROM ssl_monitors WHERE id = ? AND workspace_id = ?
  `).bind(id, workspace.id).first();

  if (!existing) {
    return json({ error: "SSL 监测目标不存在" }, 404, origin);
  }

  const nextPaused = existing.paused ? 0 : 1;
  await env.DB.prepare(`
    UPDATE ssl_monitors SET paused = ?, updated_at = ? WHERE id = ?
  `).bind(nextPaused, new Date().toISOString(), id).run();

  const updated = await env.DB.prepare(`SELECT * FROM ssl_monitors WHERE id = ?`).bind(id).first();
  return json({ success: true, monitor: formatSslMonitor(updated) }, 200, origin);
}

async function checkSslMonitorItem(workspace, request, env, origin) {
  const parsed = await readJson(request);
  if (parsed.error) {
    return json({ error: parsed.error }, parsed.status, origin);
  }

  const id = typeof parsed.data?.id === "string" ? parsed.data.id.trim() : "";
  if (!id) {
    return json({ error: "缺少 SSL 监测 ID" }, 400, origin);
  }

  const sslMon = await env.DB.prepare(`
    SELECT * FROM ssl_monitors WHERE id = ? AND workspace_id = ?
  `).bind(id, workspace.id).first();

  if (!sslMon) {
    return json({ error: "SSL 监测目标不存在" }, 404, origin);
  }
  if (sslMon.paused) {
    return json({ error: "该 SSL 监测已暂停，请先启用后再检查" }, 400, origin);
  }

  if (sslMon.last_checked_at) {
    const elapsedMs = Date.now() - Date.parse(sslMon.last_checked_at);
    if (Number.isFinite(elapsedMs) && elapsedMs >= 0 && elapsedMs < MANUAL_CHECK_COOLDOWN_MS) {
      const waitSec = Math.ceil((MANUAL_CHECK_COOLDOWN_MS - elapsedMs) / 1000);
      return json({ error: `检测过于频繁，请在 ${waitSec} 秒后再试` }, 429, origin);
    }
  }

  const sslRes = await probeSslDomain(sslMon.domain);
  await persistSslCheckResult(env, sslMon, sslRes);

  const updated = await env.DB.prepare(`SELECT * FROM ssl_monitors WHERE id = ?`).bind(id).first();
  return json({ success: true, monitor: formatSslMonitor(updated) }, 200, origin);
}

async function deleteSslMonitorItem(workspace, id, env, origin) {
  const existing = await env.DB.prepare(`
    SELECT id FROM ssl_monitors WHERE id = ? AND workspace_id = ?
  `).bind(id, workspace.id).first();

  if (!existing) {
    return json({ error: "SSL 监测目标不存在" }, 404, origin);
  }

  await env.DB.prepare(`DELETE FROM ssl_monitors WHERE id = ?`).bind(id).run();
  return json({ success: true, id }, 200, origin);
}

async function getHistory(workspace, id, request, env, origin) {
  const monitor = await env.DB.prepare(`
    SELECT id, name, url FROM monitors WHERE id = ? AND workspace_id = ?
  `).bind(id, workspace.id).first();

  if (!monitor) {
    return json({ error: "Monitor not found in current workspace" }, 404, origin);
  }

  const url = new URL(request.url);
  const requestedLimit = Number(url.searchParams.get("limit") || 50);
  const limit = Number.isInteger(requestedLimit) ? Math.min(Math.max(requestedLimit, 1), 100) : 50;

  const result = await env.DB.prepare(`
    SELECT * FROM check_records WHERE monitor_id = ? ORDER BY checked_at DESC LIMIT ?
  `).bind(id, limit).all();

  return json({
    success: true,
    monitor: { id: monitor.id, name: monitor.name, url: monitor.url },
    count: result.results.length,
    records: result.results.map(formatRecord)
  }, 200, origin);
}

async function listAlerts(workspace, request, env, origin) {
  const url = new URL(request.url);
  const requestedLimit = Number(url.searchParams.get("limit") || 50);
  const limit = Number.isInteger(requestedLimit) ? Math.min(Math.max(requestedLimit, 1), 100) : 50;

  const result = await env.DB.prepare(`
    SELECT
      a.id, a.monitor_id, a.event_type, a.message, a.status_code, a.error,
      a.created_at, a.resolved_at, a.email_status, a.email_error, a.email_sent_at,
      m.name AS monitor_name, m.url AS monitor_url
    FROM monitor_alerts a
    INNER JOIN monitors m ON m.id = a.monitor_id
    WHERE m.workspace_id = ?
    ORDER BY a.created_at DESC
    LIMIT ?
  `).bind(workspace.id, limit).all();

  const alerts = (result.results || []).map(formatAlert);
  return json({ success: true, count: alerts.length, alerts }, 200, origin);
}

async function runScheduledChecks(env, cron) {
  if (!env.DB) {
    console.error("WebGuard scheduled check skipped: D1 binding DB is missing");
    return;
  }

  const runId = makeId();
  const listResult = await env.DB.prepare(`SELECT * FROM monitors ORDER BY created_at ASC`).all();

  const rawMonitors = Array.isArray(listResult.results) ? listResult.results : [];
  const seenIds = new Set();
  const uniqueMonitors = [];

  for (const item of rawMonitors) {
    if (!item?.id || seenIds.has(item.id)) continue;
    seenIds.add(item.id);
    if (item.paused) continue;
    uniqueMonitors.push(item);
  }

  console.log(`[WebGuard Cron ${runId}] cron=${cron} activeWebTargets=${uniqueMonitors.length}`);

  for (const monitor of uniqueMonitors) {
    try {
      const target = validateTarget(monitor.url);
      if (target.error) {
        const now = new Date().toISOString();
        await persistCheckResult(env, monitor, {
          available: false,
          statusCode: null,
          statusText: "",
          errorMessage: target.error,
          latencyMs: 0,
          checkedAt: now
        });
        continue;
      }

      const probe = await probeUrl(target.url.toString());
      await persistCheckResult(env, monitor, probe);
    } catch (err) {
      console.error(`[WebGuard Cron ${runId}] Failed on web monitor ${monitor.id}:`, err);
    }
  }

  try {
    const apiRes = await env.DB.prepare(`SELECT * FROM api_monitors ORDER BY created_at ASC`).all();
    for (const apiMon of (apiRes.results || [])) {
      if (apiMon.paused) continue;
      const probe = await probeApiEndpoint(apiMon);
      await persistApiCheckResult(env, apiMon, probe);
    }
  } catch (err) {
    console.error(`[WebGuard Cron ${runId}] API monitor check error:`, err);
  }

  try {
    const sslResList = await env.DB.prepare(`SELECT * FROM ssl_monitors ORDER BY created_at ASC`).all();
    for (const sslMon of (sslResList.results || [])) {
      if (sslMon.paused) continue;
      const sslProbe = await probeSslDomain(sslMon.domain);
      await persistSslCheckResult(env, sslMon, sslProbe);
    }
  } catch (err) {
    console.error(`[WebGuard Cron ${runId}] SSL monitor check error:`, err);
  }

  await dispatchPendingAlerts(env);
  await cleanupOldRecords(env);
  console.log(`[WebGuard Cron ${runId}] finished`);
}

export default {
  async fetch(request, env) {
    const origin = request.headers.get("Origin") || "";
    const url = new URL(request.url);
    const path = url.pathname;
    const method = request.method.toUpperCase();

    if (method === "OPTIONS") {
      return new Response(null, { status: 204, headers: corsHeaders(origin) });
    }

    try {
      if (path === "/api/health" && method === "GET") {
        if (!env.DB) {
          return json({ success: false, error: "D1 binding DB is missing" }, 503, origin);
        }
        await env.DB.prepare("SELECT 1 AS ok").first();
        return await healthHandler(origin);
      }

      if (!env.DB) {
        return json({ error: "D1 database binding DB is not configured" }, 503, origin);
      }

      if (path === "/api/workspaces" && method === "GET") {
        return await listWorkspaces(env, origin);
      }
      if (path === "/api/workspaces" && method === "POST") {
        return await createWorkspace(request, env, origin);
      }

      const publicMatch = path.match(/^\/api\/public\/status\/([^/]+)$/);
      if (publicMatch && method === "GET") {
        let slug;
        try {
          slug = decodeURIComponent(publicMatch[1]);
        } catch {
          return json({ error: "Invalid slug" }, 400, origin);
        }
        return await getPublicStatus(slug, env, origin);
      }

      const resolved = await resolveWorkspace(request, env);
      if (resolved.error) {
        return json({ error: resolved.error }, resolved.status, origin);
      }
      const { workspace } = resolved;

      if (path === "/api/monitors" && method === "GET") {
        return await listMonitors(workspace, env, origin);
      }
      if (path === "/api/monitors" && method === "POST") {
        return await createMonitor(workspace, request, env, origin);
      }
      if (path === "/api/check" && method === "POST") {
        return await checkWebsite(workspace, request, env, origin);
      }
      if (path === "/api/alerts" && method === "GET") {
        return await listAlerts(workspace, request, env, origin);
      }

      const webToggleMatch = path.match(/^\/api\/monitors\/([^/]+)\/toggle$/);
      if (webToggleMatch && ["PATCH", "POST"].includes(method)) {
        return await toggleMonitorPause(workspace, decodeURIComponent(webToggleMatch[1]), env, origin);
      }

      if (path === "/api/api-monitors" && method === "GET") {
        return await listApiMonitors(workspace, env, origin);
      }
      if (path === "/api/api-monitors" && method === "POST") {
        return await createApiMonitor(workspace, request, env, origin);
      }
      if (path === "/api/api-monitors/check" && method === "POST") {
        return await checkApiMonitorItem(workspace, request, env, origin);
      }

      const apiToggleMatch = path.match(/^\/api\/api-monitors\/([^/]+)\/toggle$/);
      if (apiToggleMatch && ["PATCH", "POST"].includes(method)) {
        return await toggleApiMonitorPause(workspace, decodeURIComponent(apiToggleMatch[1]), env, origin);
      }

      const apiDelMatch = path.match(/^\/api\/api-monitors\/([^/]+)$/);
      if (apiDelMatch && method === "DELETE") {
        return await deleteApiMonitorItem(workspace, decodeURIComponent(apiDelMatch[1]), env, origin);
      }

      if (path === "/api/ssl-monitors" && method === "GET") {
        return await listSslMonitors(workspace, env, origin);
      }
      if (path === "/api/ssl-monitors" && method === "POST") {
        return await createSslMonitor(workspace, request, env, origin);
      }
      if (path === "/api/ssl-monitors/check" && method === "POST") {
        return await checkSslMonitorItem(workspace, request, env, origin);
      }

      const sslToggleMatch = path.match(/^\/api\/ssl-monitors\/([^/]+)\/toggle$/);
      if (sslToggleMatch && ["PATCH", "POST"].includes(method)) {
        return await toggleSslMonitorPause(workspace, decodeURIComponent(sslToggleMatch[1]), env, origin);
      }

      const sslDelMatch = path.match(/^\/api\/ssl-monitors\/([^/]+)$/);
      if (sslDelMatch && method === "DELETE") {
        return await deleteSslMonitorItem(workspace, decodeURIComponent(sslDelMatch[1]), env, origin);
      }

      const historyMatch = path.match(/^\/api\/monitors\/([^/]+)\/history$/);
      if (historyMatch && method === "GET") {
        let id;
        try {
          id = decodeURIComponent(historyMatch[1]);
        } catch {
          return json({ error: "Invalid monitor ID" }, 400, origin);
        }
        return await getHistory(workspace, id, request, env, origin);
      }

      const deleteMatch = path.match(/^\/api\/monitors\/([^/]+)$/);
      if (deleteMatch && method === "DELETE") {
        let id;
        try {
          id = decodeURIComponent(deleteMatch[1]);
        } catch {
          return json({ error: "Invalid monitor ID" }, 400, origin);
        }
        return await deleteMonitor(workspace, id, env, origin);
      }

      return json({ success: false, error: "API endpoint not found" }, 404, origin);
    } catch (error) {
      console.error("WebGuard API error:", error);
      return json({ success: false, error: "Internal server error" }, 500, origin);
    }
  },

  async scheduled(event, env, ctx) {
    ctx.waitUntil(runScheduledChecks(env, event.cron));
  }
};
