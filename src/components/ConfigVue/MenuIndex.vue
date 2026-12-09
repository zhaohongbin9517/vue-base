<template>
  <div class="config-layout">
    <!-- 侧边导航 -->
    <aside class="config-sider">
      <el-menu
        :default-active="$route.path"
        class="config-menu"
        router
        @open="handleOpen"
        @close="handleClose"
      >
        <el-sub-menu index="1" popper-class="editorial-submenu">
          <template #title>
            <el-icon class="config-menu__icon"><Setting /></el-icon>
            <span class="config-menu__group">通用配置</span>
            <span class="config-menu__count">2</span>
          </template>
          <el-menu-item index="/config/plan">
            <span class="config-menu__item">计划配置</span>
          </el-menu-item>
          <el-menu-item index="/config/result">
            <span class="config-menu__item">结果配置</span>
          </el-menu-item>
        </el-sub-menu>

        <el-sub-menu index="2" popper-class="editorial-submenu">
          <template #title>
            <el-icon class="config-menu__icon"><DataLine /></el-icon>
            <span class="config-menu__group">计量配置</span>
            <span class="config-menu__count">4</span>
          </template>
          <el-menu-item index="/config/all-station">
            <span class="config-menu__item">计量站一览</span>
          </el-menu-item>
          <el-menu-item index="/config/all-meter">
            <span class="config-menu__item">配置一览</span>
          </el-menu-item>
          <el-menu-item index="/config/meter">
            <span class="config-menu__item">修改配置</span>
          </el-menu-item>
          <el-menu-item index="/config/meter-tag">
            <span class="config-menu__item">参数点配置</span>
          </el-menu-item>
        </el-sub-menu>

        <el-sub-menu index="3" popper-class="editorial-submenu">
          <template #title>
            <el-icon class="config-menu__icon"><Monitor /></el-icon>
            <span class="config-menu__group">Web 配置</span>
            <span class="config-menu__count">4</span>
          </template>
          <el-menu-item index="/config/measure-web-ws">
            <span class="config-menu__item">WS 配置</span>
          </el-menu-item>
          <!-- <el-menu-item index="/config/measure-web-temp">
            <span class="config-menu__item">显示模板配置</span>
          </el-menu-item> -->
          <el-menu-item index="/config/changelog" @click="handleJumpHtml('changelog')">
            <span class="config-menu__item">变更日志</span>
          </el-menu-item>
          <el-menu-item index="/config/template-config-versions" @click="handleJumpHtml('template-config/versions')">
            <span class="config-menu__item">模板版本管理</span>
          </el-menu-item>
          <el-menu-item index="/config/template-config" @click="handleJumpHtml('template-config')">
            <span class="config-menu__item">模板配置管理</span>
          </el-menu-item>
        </el-sub-menu>

        <el-sub-menu index="4" popper-class="editorial-submenu">
          <template #title>
            <el-icon class="config-menu__icon"><Compass /></el-icon>
            <span class="config-menu__group">导航</span>
            <span class="config-menu__count">8</span>
          </template>
          <el-menu-item index="/custom-submenu/measure-manage" @click="handleNavItemClick('measure-manage')">
            <span class="config-menu__item">计量站监控</span>
          </el-menu-item>
          <el-menu-item index="/custom-submenu/batch-operator" @click="handleNavItemClick('batch-operator')">
            <span class="config-menu__item">计划管理</span>
          </el-menu-item>
          <el-menu-item index="/custom-submenu/measure-control" @click="handleNavItemClick('measure-control')">
            <span class="config-menu__item">计量监控</span>
          </el-menu-item>
          <el-menu-item index="/custom-submenu/history-data-splitpanes" @click="handleNavItemClick('history-data-splitpanes')">
            <span class="config-menu__item">结果监控</span>
          </el-menu-item>
          <el-menu-item index="/custom-submenu/user-log" @click="handleNavItemClick('user-log')">
            <span class="config-menu__item">用户日志</span>
          </el-menu-item>
          <el-menu-item index="/custom-submenu/behavior-tree-manage" @click="handleNavItemClick('behavior-tree-manage')">
            <span class="config-menu__item">行为树管理</span>
          </el-menu-item>
          <el-menu-item index="/custom-submenu/function-manage" @click="handleNavItemClick('function-manage')">
            <span class="config-menu__item">功能管理</span>
          </el-menu-item>
          <el-menu-item index="/custom-submenu/data-permission" @click="handleNavItemClick('data-permission')">
            <span class="config-menu__item">权限配置</span>
          </el-menu-item>
        </el-sub-menu>

        <el-sub-menu index="6" popper-class="editorial-submenu">
          <template #title>
            <el-icon class="config-menu__icon"><SetUp /></el-icon>
            <span class="config-menu__group">计量站控制</span>
            <span class="config-menu__count">1</span>
          </template>
          <el-menu-item index="/config/controller-op">
            <span class="config-menu__item">操作</span>
          </el-menu-item>
        </el-sub-menu>

        <el-sub-menu index="7" popper-class="editorial-submenu">
          <template #title>
            <el-icon class="config-menu__icon"><TrendCharts /></el-icon>
            <span class="config-menu__group">数据监控</span>
            <span class="config-menu__count">2</span>
          </template>
          <el-menu-item index="/config/data-update">
            <span class="config-menu__item">数据更新总览</span>
          </el-menu-item>
          <el-menu-item index="/config/web-sql-cache">
            <span class="config-menu__item">web接口sql缓存</span>
          </el-menu-item>
        </el-sub-menu>
      </el-menu>
    </aside>

    <!-- 内容区 -->
    <div class="config-main">
      <div class="config-modebar">
        <span class="config-modebar__label">导航打开方式</span>
        <el-radio-group v-model="navOpenMode" size="small">
          <el-radio-button label="direct">直接打开</el-radio-button>
          <el-radio-button label="external">外部打开</el-radio-button>
        </el-radio-group>
      </div>

      <main class="config-content" :class="{ 'config-content--embed': !!embedUrl }">
        <router-view v-if="!embedUrl" />
        <section v-else class="config-embed">
          <div class="config-embed__bar">
            <span class="config-embed__title">{{ embedName }}</span>
            <span class="config-embed__url" :title="embedUrl">{{ embedUrl }}</span>
            <div class="config-embed__actions">
              <el-button size="small" @click="openEmbedExternal">外部打开</el-button>
              <el-button size="small" @click="closeEmbed">关闭</el-button>
            </div>
          </div>
          <div class="config-embed__hint">
            若嵌入区空白或提示“拒绝连接”，说明目标站点禁止被 iframe 嵌入（X-Frame-Options / CSP frame-ancestors），请改用外部打开。
          </div>
          <div class="config-embed__body">
            <iframe
              :key="iframeKey"
              :src="embedUrl"
              class="config-embed__frame"
              referrerpolicy="no-referrer"
              @load="handleIframeLoad"
            ></iframe>
            <div v-if="iframeLoading" class="config-embed__mask">
              <el-icon class="is-loading config-embed__spin"><Loading /></el-icon>
              <span>页面加载中…</span>
            </div>
            <div v-else-if="iframeTimedOut" class="config-embed__mask config-embed__mask--error">
              <p class="config-embed__mask-title">页面长时间无响应</p>
              <p class="config-embed__mask-desc">可能被目标站点的 X-Frame-Options / CSP 拦截，建议改为外部打开。</p>
              <div class="config-embed__actions">
                <el-button type="primary" size="small" @click="openEmbedExternal">改为外部打开</el-button>
                <el-button size="small" @click="reloadEmbed">重新加载</el-button>
                <el-button size="small" @click="closeEmbed">关闭嵌入</el-button>
              </div>
            </div>
          </div>
        </section>
      </main>
    </div>
  </div>
</template>

<script>
import { getAuthToken, getAuthUser, getAuthAlias, getAuthPermissionKeys } from '@/api/userUtils/auth'
import { getWebPort } from '@/api/configUtils/config'
import { Setting, DataLine, Monitor, Compass, SetUp, TrendCharts, Loading } from '@element-plus/icons-vue'

// 导航分组页面标识 -> 名称
const NAV_PAGES = {
  'measure-manage': '计量站监控',
  'batch-operator': '计划管理',
  'measure-control': '计量监控',
  'history-data-splitpanes': '结果监控',
  'user-log': '用户日志',
  'behavior-tree-manage': '行为树管理',
  'function-manage': '功能管理',
  'data-permission': '权限配置'
}
// 内嵌页面加载超时（毫秒）
const IFRAME_LOAD_TIMEOUT = 15000

export default {
  name: 'MenuIndex',
  components: { Setting, DataLine, Monitor, Compass, SetUp, TrendCharts, Loading },
  data() {
    return {
      webPort: '',
      configWebPort: '',
      behavior_web_port: '',
      server_control_web_port: '',
      // 导航分组打开方式：direct=页面内 iframe 嵌入，external=新页签
      navOpenMode: 'external',
      embedUrl: '',
      embedName: '',
      iframeLoading: false,
      iframeTimedOut: false,
      iframeNonce: 0,
      iframeTimer: null,
    }
  },
  computed: {
    iframeKey() {
      return `${this.embedUrl}#${this.iframeNonce}`
    }
  },
  watch: {
    '$route.path'(path) {
      this.syncEmbedWithRoute(path)
    },
    navOpenMode(mode) {
      if (mode === 'direct') {
        this.syncEmbedWithRoute(this.$route.path)
      } else {
        this.closeEmbed()
      }
    }
  },
  mounted() {
    getWebPort().then(res => {
      this.webPort = res.measure_web
      this.configWebPort = res.config_web
      this.behavior_web_port = res.behavior_web_port
      this.server_control_web_port = res.server_control_web_port
      this.syncEmbedWithRoute(this.$route.path)
    })
  },
  beforeUnmount() {
    this.stopIframeTimer()
  },
  methods: {
    // 导航分组菜单点击：按当前模式决定内嵌还是新页签
    handleNavItemClick(pageName) {
      if (this.navOpenMode === 'external') {
        this.handleJumpHtml(pageName)
      } else {
        this.openEmbed(pageName)
      }
    },
    // 根据路由同步内嵌页面；离开导航路由时关闭嵌入，避免残留旧页面
    syncEmbedWithRoute(path) {
      if (this.navOpenMode !== 'direct') return
      const matched = /^\/custom-submenu\/([^/?#]+)/.exec(path || '')
      if (matched && NAV_PAGES[matched[1]]) {
        this.openEmbed(matched[1])
      } else {
        this.closeEmbed()
      }
    },
    openEmbed(pageName) {
      const url = this.buildJumpUrl(pageName)
      if (!url) {
        this.$message.warning('目标地址尚未就绪，请稍后重试')
        return
      }
      this.embedName = NAV_PAGES[pageName] || pageName
      // 同一地址且未超时，保持现状
      if (url === this.embedUrl && !this.iframeTimedOut) return
      this.embedUrl = url
      this.iframeLoading = true
      this.iframeTimedOut = false
      this.iframeNonce += 1
      this.startIframeTimer()
    },
    reloadEmbed() {
      if (!this.embedUrl) return
      this.iframeLoading = true
      this.iframeTimedOut = false
      this.iframeNonce += 1
      this.startIframeTimer()
    },
    closeEmbed() {
      this.stopIframeTimer()
      this.embedUrl = ''
      this.embedName = ''
      this.iframeLoading = false
      this.iframeTimedOut = false
    },
    openEmbedExternal() {
      const url = this.embedUrl
      if (!url) return
      this.closeEmbed()
      window.open(url, '_blank')
    },
    handleIframeLoad() {
      this.stopIframeTimer()
      this.iframeLoading = false
      this.iframeTimedOut = false
    },
    startIframeTimer() {
      this.stopIframeTimer()
      this.iframeTimer = setTimeout(() => {
        if (this.iframeLoading) {
          this.iframeLoading = false
          this.iframeTimedOut = true
        }
        this.iframeTimer = null
      }, IFRAME_LOAD_TIMEOUT)
    },
    stopIframeTimer() {
      if (this.iframeTimer) {
        clearTimeout(this.iframeTimer)
        this.iframeTimer = null
      }
    },
    buildJumpUrl(pageName) {
      //获取ip
      let ip = window.location.hostname

      // 获取本地缓存的认证信息
      const authToken = getAuthToken()
      const authUser = getAuthUser()
      const authAlias = getAuthAlias()
      const authPermissionKeys = getAuthPermissionKeys()

      // 构建包含认证信息的URL参数
      let url = ''
      // 根据页面名称构建URL
      switch (pageName) {
        case 'behavior-tree-manage':
          if (!this.behavior_web_port || this.behavior_web_port === 'null') return ''
          url = `http://${ip}:${this.behavior_web_port}/`
          break;
        case 'server-control':
        case 'function-manage':
          if (!this.server_control_web_port || this.server_control_web_port === 'null') return ''
          url = `http://${ip}:${this.server_control_web_port}/`
          break;
        case 'data-permission':
          if (!this.webPort || this.webPort === 'null') return ''
          url = `http://${ip}:${this.webPort}/#/setting/account/dataPermission`
          break;
        default:
          if (!this.webPort || this.webPort === 'null') return ''
          url = `http://${ip}:${this.webPort}/#/${pageName}`
          break;
      }
      if (authToken) {
            // 处理token，删除前缀"Bearer "
            const processedToken = authToken.replace(/^Bearer\s+/i, '')
            // 在URL中添加认证信息参数
            const authInfo = encodeURIComponent(JSON.stringify({
              token: processedToken,
              user: authUser,
              alias: authAlias,
              permissionKeys: authPermissionKeys
            }))
            url = `${url}?authInfo=${authInfo}`
      }
      return url
    },
    handleJumpHtml(pageName) {
      const url = this.buildJumpUrl(pageName)
      if (!url) return
      // 打开新窗口
      window.open(url, '_blank')
    },
    handleOpen(key, keyPath) {
      console.log('打开:', key, keyPath)
    },
    handleClose(key, keyPath) {
      console.log('关闭:', key, keyPath)
    }
  }
}
</script>

<style scoped>
.config-layout {
  height: calc(100vh - 64px);
  display: flex;
  background: var(--bg-canvas);
}

/* ============ 侧边导航 ============ */
.config-sider {
  width: 208px;
  flex-shrink: 0;
  background: #ffffff;
  border-right: 1px solid #eceef1;
  padding: 14px 0;
  overflow-y: auto;
}

.config-menu {
  border-right: none !important;
  padding: 0 10px;
  --el-menu-bg-color: transparent;
  --el-menu-hover-bg-color: transparent;
  --el-menu-text-color: #3f4650;
  --el-menu-active-color: #1f2329;
}

/* 菜单分组标题 */
.config-menu :deep(.el-sub-menu) {
  margin-bottom: 6px;
}
.config-menu :deep(.el-sub-menu__title) {
  display: flex;
  align-items: center;
  height: 42px;
  line-height: 42px;
  padding: 0 8px !important;
  border-radius: 6px;
  color: #1f2329;
  font-family: inherit;
  font-size: 14px;
  font-weight: 600;
  letter-spacing: 0;
  transition: background 0.15s ease;
}
.config-menu :deep(.el-sub-menu__title:hover) {
  background: #f7f8fa;
  color: #1f2329;
}
.config-menu__icon {
  font-size: 15px;
  color: #4b5563;
  margin-right: 8px;
}
.config-menu__group {
  color: #1f2329;
  font-family: inherit;
  font-size: 14px;
  font-weight: 600;
  letter-spacing: 0;
  white-space: nowrap;
}
.config-menu__count {
  margin-left: auto;
  min-width: 20px;
  height: 20px;
  line-height: 20px;
  padding: 0 5px;
  border-radius: 4px;
  background: #f2f3f5;
  color: #9aa1ab;
  font-size: 11px;
  font-weight: 500;
  text-align: center;
}
.config-menu :deep(.el-sub-menu__icon-arrow) {
  position: static;
  top: auto;
  right: auto;
  margin: 0 0 0 8px;
  font-size: 12px;
  color: #aab0b9;
}

/* 分组标题选中态：组内有子项激活时 */
.config-menu :deep(.el-sub-menu.is-active > .el-sub-menu__title) {
  position: relative;
  background: #eef5ff;
}
.config-menu :deep(.el-sub-menu.is-active > .el-sub-menu__title)::before {
  content: '';
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  width: 3px;
  height: 20px;
  border-radius: 2px;
  background: #2f7df6;
}
.config-menu :deep(.el-sub-menu.is-active > .el-sub-menu__title .config-menu__icon),
.config-menu :deep(.el-sub-menu.is-active > .el-sub-menu__title .config-menu__group) {
  color: #1a73e8;
}
.config-menu :deep(.el-sub-menu.is-active > .el-sub-menu__title .config-menu__count) {
  background: #dbe9ff;
  color: #2f7df6;
}
.config-menu :deep(.el-sub-menu.is-active > .el-sub-menu__title .el-sub-menu__icon-arrow) {
  color: #5b8de0;
}

/* 展开子菜单容器 */
.config-menu :deep(.el-menu--inline) {
  position: relative;
  background: transparent !important;
  padding: 4px 0 2px;
}

/* 菜单项：左边缘与分组标题文字起始位置对齐 */
.config-menu :deep(.el-menu-item) {
  height: 36px;
  line-height: 34px;
  margin: 0 0 6px 15px;
  padding: 0 12px !important;
  background: #f8f9fa;
  border: 1px solid #eef0f3;
  border-radius: 6px;
  color: #3f4650;
  font-family: inherit;
  font-size: 13px;
  letter-spacing: 0;
  transition: background 0.15s ease, border-color 0.15s ease, color 0.15s ease;
}
.config-menu :deep(.el-menu-item:last-child) {
  margin-bottom: 0;
}
.config-menu :deep(.el-menu-item:hover) {
  background: #f2f4f7;
  border-color: #e3e7ec;
  color: #1f2329;
}
.config-menu :deep(.el-menu-item.is-active) {
  background: #e8f1fe;
  border-color: #a9caf7;
  color: #1a73e8;
  font-weight: 600;
}
.config-menu :deep(.el-menu-item.is-active) .config-menu__item {
  color: #1a73e8;
}
/* 隐藏全局菜单的左侧高亮竖条，选中态由蓝色卡片描边表达 */
.config-menu :deep(.el-menu-item.is-active)::before {
  display: none;
}
.config-menu__item {
  font-family: inherit;
  font-size: 13px;
  color: inherit;
}

/* ============ 内容区 ============ */
.config-main {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
}

/* 右侧打开方式选择器 */
.config-modebar {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 10px;
  padding: 8px 24px;
  background: #ffffff;
  border-bottom: 1px solid #eceef1;
  flex-shrink: 0;
}
.config-modebar__label {
  font-size: 12px;
  color: #6b7280;
}

.config-content {
  flex: 1;
  min-height: 0;
  overflow: auto;
  padding: var(--space-7) var(--space-8);
}
.config-content--embed {
  padding: 0;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

/* 内嵌页面 */
.config-embed {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  background: #ffffff;
}
.config-embed__bar {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 8px 16px;
  border-bottom: 1px solid #eceef1;
  flex-shrink: 0;
}
.config-embed__title {
  font-size: 13px;
  font-weight: 600;
  color: #1f2329;
  white-space: nowrap;
}
.config-embed__url {
  flex: 1;
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  font-family: 'JetBrains Mono', 'SFMono-Regular', Consolas, monospace;
  font-size: 11px;
  color: #98a1ac;
}
.config-embed__actions {
  display: flex;
  gap: 8px;
  flex-shrink: 0;
}
.config-embed__hint {
  padding: 6px 16px;
  font-size: 12px;
  color: #8a5a12;
  background: #fbf0da;
  border-bottom: 1px solid #f0e0c2;
  flex-shrink: 0;
}
.config-embed__body {
  position: relative;
  flex: 1;
  min-height: 0;
}
.config-embed__frame {
  width: 100%;
  height: 100%;
  border: 0;
  display: block;
  background: #ffffff;
}
.config-embed__mask {
  position: absolute;
  inset: 0;
  z-index: 2;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  background: rgba(255, 255, 255, 0.95);
  font-size: 13px;
  color: #4b5563;
}
.config-embed__mask--error {
  color: #8a5a12;
}
.config-embed__spin {
  font-size: 22px;
  color: #2f7df6;
}
.config-embed__mask-title {
  margin: 0;
  font-size: 14px;
  font-weight: 600;
}
.config-embed__mask-desc {
  margin: 0 0 6px;
  font-size: 12px;
  color: #8a7a5e;
}
</style>
