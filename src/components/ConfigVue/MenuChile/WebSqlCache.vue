<!--
  web 接口 SQL 缓存
  查看各 web 接口最近一次执行时缓存的 SQL 语句与参数，便于接口排查
-->
<template>
  <div class="wsql-page">
    <div class="page-header">
      <h2 class="page-title">
        <el-icon class="title-icon"><DataLine /></el-icon>
        web接口sql缓存
      </h2>
      <p class="page-desc">展示 web 接口最近一次执行时缓存的 SQL 与参数，供接口排查使用</p>
    </div>

    <!-- 汇总信息 -->
    <div class="wsql-stats">
      <div class="wsql-stat">
        <span class="wsql-stat__label">缓存条目</span>
        <span class="wsql-stat__value">{{ summary.entries }}</span>
      </div>
      <div class="wsql-stat">
        <span class="wsql-stat__label">接口数</span>
        <span class="wsql-stat__value">{{ summary.commands }}</span>
      </div>
      <div class="wsql-stat">
        <span class="wsql-stat__label">模块数</span>
        <span class="wsql-stat__value">{{ summary.modules }}</span>
      </div>
      <div class="wsql-stat">
        <span class="wsql-stat__label">连接池</span>
        <span class="wsql-stat__value">{{ summary.pools }}</span>
      </div>
    </div>

    <el-card class="config-card" shadow="hover">
      <template #header>
        <div class="card-header">
          <el-icon class="header-icon"><Document /></el-icon>
          <span>接口 SQL 缓存</span>
          <span class="wsql-refresh-time" v-if="lastRefreshTime">最近刷新：{{ lastRefreshTime }}</span>
        </div>
      </template>

      <!-- 筛选区域 -->
      <div class="filter-section">
        <el-select
          v-model="moduleFilter"
          clearable
          placeholder="按模块筛选"
          class="filter-select"
        >
          <el-option v-for="m in moduleOptions" :key="m" :label="m" :value="m" />
        </el-select>
        <el-input
          v-model="searchKeyword"
          clearable
          placeholder="搜索接口 / SQL / 参数"
          class="filter-input"
        >
          <template #prefix>
            <el-icon><Search /></el-icon>
          </template>
        </el-input>
        <el-button type="primary" :icon="RefreshRight" :loading="loading" @click="handleManualRefresh">
          刷新
        </el-button>
      </div>

      <el-table
        :data="filteredRows"
        v-loading="loading"
        border
        stripe
        class="config-table"
        empty-text="暂无缓存的接口 SQL 数据"
      >
        <el-table-column prop="module" label="模块" width="220" show-overflow-tooltip />
        <el-table-column prop="method" label="方式" width="90" align="center">
          <template #default="{ row }">
            <el-tag size="small" type="info">{{ row.method }}</el-tag>
          </template>
        </el-table-column>
        <el-table-column prop="command" label="接口" min-width="180" show-overflow-tooltip />
        <el-table-column prop="pool" label="连接池" width="130" show-overflow-tooltip />
        <el-table-column label="SQL" min-width="360">
          <template #default="{ row }">
            <pre class="wsql-code">{{ row.sql }}</pre>
          </template>
        </el-table-column>
        <el-table-column label="参数" min-width="220">
          <template #default="{ row }">
            <pre class="wsql-code">{{ formatArgs(row.args) }}</pre>
          </template>
        </el-table-column>
      </el-table>
    </el-card>
  </div>
</template>

<script>
import { DataLine, Document, Search, RefreshRight } from '@element-plus/icons-vue'
import { getWebSqlCache } from '@/api/configUtils/config'

// 自动刷新间隔（毫秒）
const AUTO_REFRESH_INTERVAL = 10000

// 时间展示统一使用服务端所在时区，避免浏览器时区差异
const DISPLAY_TIME_ZONE = 'Asia/Shanghai'
const TIME_FORMATTER = new Intl.DateTimeFormat('zh-CN', {
  timeZone: DISPLAY_TIME_ZONE,
  year: 'numeric',
  month: '2-digit',
  day: '2-digit',
  hour: '2-digit',
  minute: '2-digit',
  second: '2-digit',
  hourCycle: 'h23'
})

export default {
  name: 'WebSqlCache',
  components: { DataLine, Document, Search, RefreshRight },
  data() {
    return {
      loading: false,
      rows: [],
      moduleFilter: '',
      searchKeyword: '',
      lastRefreshTime: '',
      timerId: null,
      requesting: false,
      errorNotified: false
    }
  },
  computed: {
    moduleOptions() {
      return [...new Set(this.rows.map(row => row.module).filter(Boolean))]
    },
    filteredRows() {
      const keyword = this.searchKeyword.trim().toLowerCase()
      return this.rows.filter(row => {
        if (this.moduleFilter && row.module !== this.moduleFilter) return false
        if (!keyword) return true
        const text = [row.module, row.method, row.command, row.pool, row.sql, this.formatArgs(row.args)]
          .map(v => String(v || '').toLowerCase())
          .join(' ')
        return text.includes(keyword)
      })
    },
    summary() {
      return {
        entries: this.rows.length,
        commands: new Set(this.rows.map(row => row.command).filter(Boolean)).size,
        modules: new Set(this.rows.map(row => row.module).filter(Boolean)).size,
        pools: new Set(this.rows.map(row => row.pool).filter(Boolean)).size
      }
    }
  },
  mounted() {
    this.fetchData()
    this.startAutoRefresh()
    document.addEventListener('visibilitychange', this.handleVisibilityChange)
  },
  beforeUnmount() {
    this.stopAutoRefresh()
    document.removeEventListener('visibilitychange', this.handleVisibilityChange)
  },
  methods: {
    startAutoRefresh() {
      this.stopAutoRefresh()
      this.timerId = setInterval(() => {
        if (document.hidden) return
        this.fetchData({ silent: true })
      }, AUTO_REFRESH_INTERVAL)
    },
    stopAutoRefresh() {
      if (this.timerId) {
        clearInterval(this.timerId)
        this.timerId = null
      }
    },
    /* 页面隐藏时停表，重新可见时补一次静默刷新并恢复计时 */
    handleVisibilityChange() {
      if (document.hidden) {
        this.stopAutoRefresh()
      } else {
        this.fetchData({ silent: true })
        this.startAutoRefresh()
      }
    },
    handleManualRefresh() {
      this.fetchData()
      this.startAutoRefresh()
    },
    async fetchData({ silent = false } = {}) {
      if (silent && this.requesting) return
      this.requesting = true
      if (!silent) this.loading = true
      try {
        const res = await getWebSqlCache()
        this.rows = Array.isArray(res) ? res : []
        this.lastRefreshTime = this.formatTime(Date.now())
        this.errorNotified = false
      } catch (e) {
        // 连续失败只提示一次，避免自动刷新反复弹错
        if (!silent || !this.errorNotified) {
          this.$message.error(e?.message || '获取 web 接口 SQL 缓存失败')
          this.errorNotified = true
        }
      } finally {
        this.requesting = false
        if (!silent) this.loading = false
      }
    },
    formatArgs(args) {
      if (args === null || args === undefined) return '—'
      if (typeof args === 'string') return args
      try {
        return JSON.stringify(args, null, 2)
      } catch (e) {
        return String(args)
      }
    },
    formatTime(ms) {
      if (!ms && ms !== 0) return '—'
      const d = new Date(Number(ms))
      if (isNaN(d.getTime())) return String(ms)
      const parts = {}
      TIME_FORMATTER.formatToParts(d).forEach(p => {
        if (p.type !== 'literal') parts[p.type] = p.value
      })
      return `${parts.year}-${parts.month}-${parts.day} ${parts.hour}:${parts.minute}:${parts.second}`
    }
  }
}
</script>

<style scoped>
.wsql-page {
  padding: 0;
  background: transparent;
}

.page-header {
  margin-bottom: var(--space-5);
}

.page-title {
  font-family: var(--font-display);
  font-size: 1.75rem;
  font-weight: 600;
  color: var(--ink-1);
  margin: 0 0 var(--space-2) 0;
  display: flex;
  align-items: center;
  gap: var(--space-2);
}

.title-icon {
  font-size: 26px;
  color: var(--ink-1);
}

.page-desc {
  font-size: 14px;
  color: var(--ink-2);
  margin: 0;
}

/* 汇总信息 */
.wsql-stats {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-3);
  margin-bottom: var(--space-5);
}

.wsql-stat {
  display: flex;
  flex-direction: column;
  gap: 4px;
  min-width: 120px;
  padding: var(--space-3) var(--space-4);
  background: var(--bg-surface);
  border: 1px solid var(--border-hair);
  border-radius: var(--radius-sm);
}

.wsql-stat__label {
  font-size: 12px;
  color: var(--ink-3);
  letter-spacing: 0.04em;
}

.wsql-stat__value {
  font-family: var(--font-display);
  font-size: 1.5rem;
  font-weight: 600;
  color: var(--ink-1);
}

.config-card {
  margin-bottom: var(--space-5);
}

.card-header {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  font-weight: 600;
  color: var(--ink-1);
}

.header-icon {
  color: var(--ink-1);
}

.wsql-refresh-time {
  margin-left: auto;
  font-size: 12px;
  font-weight: 400;
  color: var(--ink-3);
}

/* 筛选区域 */
.filter-section {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: var(--space-3);
  margin-bottom: var(--space-4);
  padding-bottom: var(--space-4);
  border-bottom: 1px solid var(--border-hair);
}

.filter-select {
  width: 220px;
}

.filter-input {
  width: 260px;
}

.filter-input :deep(.el-input__wrapper) {
  background: var(--bg-subtle);
  border-radius: var(--radius-sm);
}

.config-table {
  margin-top: var(--space-4);
}

/* SQL / 参数代码块 */
.wsql-code {
  margin: 0;
  max-height: 160px;
  overflow: auto;
  font-family: 'JetBrains Mono', 'SFMono-Regular', Consolas, monospace;
  font-size: 12px;
  line-height: 1.5;
  color: var(--ink-1);
  white-space: pre-wrap;
  word-break: break-all;
}
</style>
