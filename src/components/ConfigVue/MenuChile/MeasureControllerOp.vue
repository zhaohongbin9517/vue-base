<template>
  <div class="mc-panel">
    <!-- 头部条 -->
    <header class="mc-header">
      <div class="mc-header__left">
        <span class="mc-header__dot" :class="`mc-header__dot--${activeColor}`"></span>
        <h1 class="mc-header__title">计量站控制台</h1>
        <span class="mc-header__sub">MEASURE STATION CONTROL</span>
      </div>
      <div class="mc-header__right">
        <span class="mc-header__meta">{{ stationOptions.length }} STATIONS</span>
      </div>
    </header>

    <!-- 主体：左右结构 -->
    <div class="mc-body">
      <!-- 左侧：操作列表 -->
      <aside class="mc-aside">
        <div class="mc-aside__label">操作指令</div>
        <nav class="mc-nav">
          <button
            v-for="item in navItems"
            :key="item.key"
            class="mc-nav__item"
            :class="{ 'mc-nav__item--active': activeNavKey === item.key }"
            :style="activeNavKey === item.key ? { '--accent': navAccent(item), '--accent-soft': navSoft(item) } : {}"
            @click="handleNavClick(item)"
          >
            <span class="mc-nav__icon" :style="{ '--accent': navAccent(item) }">{{ item.icon }}</span>
            <span class="mc-nav__text">
              <span class="mc-nav__name">{{ item.name }}</span>
              <span class="mc-nav__desc">{{ item.desc }}</span>
            </span>
            <span class="mc-nav__arrow" v-if="activeNavKey === item.key">▸</span>
          </button>
        </nav>
        <div class="mc-aside__footer">
          <span class="mc-aside__tag">v2.0</span>
          <span class="mc-aside__hint">选择指令后配置参数并执行</span>
        </div>
      </aside>

      <!-- 右侧：上下结构 -->
      <section class="mc-main">
        <!-- 右上：指令配置区 -->
        <div class="mc-config">
          <!-- 站点工具：顶部共享站点选择 + 页签 -->
          <div v-if="isToolOp" class="mc-tool-head">
            <div class="mc-tool-head__row">
              <label class="mc-field__label">当前站点</label>
              <el-select
                v-model="stationId"
                filterable
                clearable
                placeholder="搜索或选择计量站"
                class="mc-tool-head__select"
              >
                <el-option v-for="s in stationOptions" :key="s" :label="s" :value="s" />
              </el-select>
              <span class="mc-tool-head__state" :class="{ 'is-empty': !stationId }">
                {{ stationId ? `已选站点：${stationId}` : '未选择站点，各页签操作按钮不可用' }}
              </span>
              <span class="mc-config__path">/measure_controller/{{ activeOp.endpoint }}</span>
            </div>
            <div class="mc-tabs">
              <button
                v-for="tab in toolTabs"
                :key="tab.key"
                class="mc-tabs__item"
                :class="{ 'mc-tabs__item--active': currentOp === tab.key }"
                :style="currentOp === tab.key ? { '--accent': tab.color, '--accent-soft': tab.soft } : {}"
                @click="selectToolTab(tab.key)"
              >
                <span class="mc-tabs__icon">{{ tab.icon }}</span>
                <span class="mc-tabs__name">{{ tab.name }}</span>
                <span class="mc-tabs__desc">{{ tab.desc }}</span>
              </button>
            </div>
          </div>

          <!-- 其他指令：原有标题条 -->
          <div v-else class="mc-config__bar">
            <span class="mc-config__chip" :style="{ background: activeOp.color }">{{ activeOp.tag }}</span>
            <h2 class="mc-config__title">{{ activeOp.name }}</h2>
            <span class="mc-config__path">/measure_controller/{{ activeOp.endpoint }}</span>
          </div>

          <div class="mc-config__form">
            <!-- 站点工具未选站提示 -->
            <div v-if="isToolOp && !stationId" class="mc-field mc-field--notice">
              <el-icon class="mc-field__icon"><Warning /></el-icon>
              <span>请先在上方选择计量站，选择后再执行当前页签的操作。</span>
            </div>

            <!-- 重启单个 -->
            <template v-if="currentOp === 'restart_one'">
              <div class="mc-config__action">
                <el-button
                  type="warning"
                  :icon="RefreshRight"
                  :loading="restartOneLoading"
                  :disabled="!stationId"
                  @click="handleRestartOne"
                  class="mc-btn mc-btn--warn"
                >
                  执行重启
                </el-button>
              </div>
            </template>

            <!-- 重启全部 -->
            <template v-if="currentOp === 'restart_all'">
              <div class="mc-field mc-field--notice">
                <el-icon class="mc-field__icon"><Warning /></el-icon>
                <span>将对全部 <strong>{{ stationOptions.length }}</strong> 个计量站执行重启操作，影响范围较大。</span>
              </div>
              <div class="mc-config__action">
                <el-button
                  type="danger"
                  :icon="RefreshRight"
                  :loading="restartAllLoading"
                  @click="handleRestartAll"
                  class="mc-btn mc-btn--danger"
                >
                  执行全部重启
                </el-button>
              </div>
            </template>

            <!-- 配置检查 -->
            <template v-if="currentOp === 'check_config'">
              <div class="mc-field mc-field--col">
                <label class="mc-field__label">检测项</label>
                <div class="mc-check-items">
                  <el-checkbox v-model="checkAllItems" @change="handleCheckAllChange" class="mc-check-all">全选</el-checkbox>
                  <el-checkbox-group v-model="checkItems" class="mc-check-group" @change="handleCheckItemsChange">
                    <el-checkbox v-for="opt in checkItemOptions" :key="opt.key" :label="opt.key">{{ opt.name }}</el-checkbox>
                  </el-checkbox-group>
                </div>
              </div>
              <div class="mc-config__action">
                <el-button
                  type="primary"
                  :icon="View"
                  :loading="checkLoading"
                  :disabled="!stationId || checkItems.length === 0"
                  @click="handleCheckConfig"
                  class="mc-btn mc-btn--info"
                >
                  执行检查
                </el-button>
              </div>
            </template>

            <!-- 清空scada缓存 -->
            <template v-if="currentOp === 'clear_cache'">
              <div class="mc-field mc-field--notice">
                <el-icon class="mc-field__icon" style="color: #0891b2;"><Warning /></el-icon>
                <span>将清空计量系统 scada 缓存（etag 与对象关系缓存），可能短暂影响数据读取。</span>
              </div>
              <div class="mc-config__action">
                <el-button
                  type="primary"
                  :icon="RefreshRight"
                  :loading="clearCacheLoading"
                  @click="handleClearCache"
                  class="mc-btn mc-btn--purple"
                >
                  执行清空
                </el-button>
              </div>
            </template>

            <!-- 获取进程信息 -->
            <template v-if="currentOp === 'process_info'">
              <div class="mc-config__action">
                <el-button
                  type="primary"
                  :icon="View"
                  :loading="processInfoLoading"
                  :disabled="!stationId"
                  @click="handleProcessInfo"
                  class="mc-btn mc-btn--info"
                >
                  获取进程信息
                </el-button>
              </div>
            </template>

            <!-- 日志查看 -->
            <template v-if="currentOp === 'view_logs'">
              <div class="mc-config__action">
                <el-button
                  type="primary"
                  :icon="Search"
                  :loading="logLoading"
                  :disabled="!stationId"
                  @click="handleLogSearch"
                  class="mc-btn mc-btn--info"
                >
                  搜索日志
                </el-button>
                <el-button
                  :icon="RefreshLeft"
                  :disabled="!logHasSearched"
                  @click="handleLogClear"
                  style="margin-left: 8px"
                >
                  清空
                </el-button>
                <el-button
                  :icon="Download"
                  :disabled="!logDisplayLogs.length"
                  @click="handleLogExport"
                  style="margin-left: 8px"
                >
                  导出
                </el-button>
              </div>
            </template>

            <!-- 查看错误日志 -->
            <template v-if="currentOp === 'view_error_logs'">
              <div class="mc-field mc-field--notice">
                <el-icon class="mc-field__icon" style="color: #dc2626;"><Warning /></el-icon>
                <span>将获取全部计量站的错误日志，按站分组展示。</span>
              </div>
              <div class="mc-config__action">
                <el-button
                  type="danger"
                  :icon="View"
                  :loading="errorLogLoading"
                  @click="handleGetErrorLog"
                  class="mc-btn mc-btn--danger"
                >
                  获取错误日志
                </el-button>
                <el-button
                  type="warning"
                  :icon="RefreshLeft"
                  :loading="errorLogClearLoading"
                  :disabled="!errorLogData.length"
                  @click="handleClearErrorLog"
                  style="margin-left: 8px"
                >
                  清空错误日志
                </el-button>
              </div>
            </template>
          </div>
        </div>

        <!-- 右下：结果区（终端风格） -->
        <div class="mc-result">
          <div class="mc-result__bar">
            <span class="mc-result__dot" :class="resultDotClass"></span>
            <span class="mc-result__title">输出结果</span>
            <span class="mc-result__status">{{ resultStatusText }}</span>
            <button v-if="hasResult" class="mc-result__clear" @click="clearResult">清除</button>
          </div>

          <div class="mc-result__body">
            <!-- 无结果占位 -->
            <div v-if="!hasResult" class="mc-result__empty">
              <span class="mc-result__placeholder">等待指令执行…</span>
            </div>

            <!-- 重启结果表格 -->
            <template v-else-if="currentOp === 'restart_one' || currentOp === 'restart_all'">
              <div class="mc-result__scroll">
                <table class="mc-table">
                  <thead>
                    <tr>
                      <th style="width:48px">#</th>
                      <th>STATION_ID</th>
                      <th>PID</th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr v-for="(row, i) in currentResultData" :key="i">
                      <td class="mc-table__idx">{{ String(i + 1).padStart(3, '0') }}</td>
                      <td class="mc-table__mono">{{ row.station_id }}</td>
                      <td class="mc-table__mono mc-table__pid">{{ row.pid }}</td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </template>

            <!-- 检查结果（结构化展示） -->
            <template v-else-if="currentOp === 'check_config' && checkResultData">
              <div class="mc-check-result">
                <div
                  v-for="item in checkResultList"
                  :key="item.key"
                  class="mc-check-item"
                >
                  <div class="mc-check-item__head" :class="item.status">
                    <span class="mc-check-item__icon">{{ item.icon }}</span>
                    <span class="mc-check-item__name">{{ item.name }}</span>
                    <span class="mc-check-item__msg">{{ item.msg }}</span>
                  </div>
                  <div v-if="item.child && item.child.values && item.child.values.length > 0" class="mc-check-item__child">
                    <table class="mc-table mc-table--check">
                      <thead>
                        <tr>
                          <th v-for="(t, i) in item.child.title" :key="i">{{ t }}</th>
                        </tr>
                      </thead>
                      <tbody>
                        <tr v-for="(row, i) in item.child.values" :key="i">
                          <td v-for="(cell, j) in row" :key="j">{{ cell }}</td>
                        </tr>
                      </tbody>
                    </table>
                  </div>
                </div>
              </div>
            </template>

            <!-- 清空缓存结果 -->
            <template v-else-if="currentOp === 'clear_cache' && clearCacheResult">
              <div class="mc-result__alert success">
                <span class="mc-result__alert-icon">✓</span>
                <span class="mc-result__alert-text">{{ clearCacheResult }}</span>
              </div>
            </template>

            <!-- 进程信息结果（结构化展示） -->
            <template v-else-if="currentOp === 'process_info' && processInfoData">
              <div v-if="processInfoData.alive === false" class="mc-result__alert error">
                <span class="mc-result__alert-icon">⚠</span>
                <span class="mc-result__alert-text">{{ processInfoData.msg || '进程不存在' }}</span>
              </div>
              <div v-else class="mc-process-result">
                <!-- 概览卡片 -->
                <div class="mc-process-overview">
                  <div class="mc-process-overview__item">
                    <span class="mc-process-overview__label">站ID</span>
                    <span class="mc-process-overview__val">{{ processInfoData.station_id }}</span>
                  </div>
                  <div class="mc-process-overview__item">
                    <span class="mc-process-overview__label">PID</span>
                    <span class="mc-process-overview__val mc-table__mono">{{ processInfoData.pid }}</span>
                  </div>
                  <div class="mc-process-overview__item">
                    <span class="mc-process-overview__label">程序状态</span>
                    <span class="mc-process-overview__val" :class="processInfoData.status.code">{{ processInfoData.status.name }}</span>
                  </div>
                  <div class="mc-process-overview__item">
                    <span class="mc-process-overview__label">计量模式</span>
                    <span class="mc-process-overview__val">{{ processInfoData.measure_mode.name }}</span>
                  </div>
                </div>
                <!-- 进程监控指标 -->
                <div v-if="processInfoData.process_info && Object.keys(processInfoData.process_info).length" class="mc-process-proc">
                  <div class="mc-process-proc__title">进程监控</div>
                  <div class="mc-process-proc__grid">
                    <div v-for="(val, key) in processInfoData.process_info" :key="key" class="mc-process-proc__cell">
                      <span class="mc-process-proc__k">{{ key }}</span>
                      <span class="mc-process-proc__v">{{ val }}</span>
                    </div>
                  </div>
                </div>
                <!-- 实时数据 -->
                <div v-if="processInfoData.alarm_data" class="mc-process-groups">
                  <div class="mc-process-group">
                    <div class="mc-process-group__title mc-process-group__title--toggle" @click="alarmCollapse.chang_alarm = !alarmCollapse.chang_alarm">
                      <span class="mc-process-group__arrow" :class="{ 'is-collapsed': alarmCollapse.chang_alarm }">▾</span>
                      变化实时数据 (chang_alarm_data)
                    </div>
                    <div v-show="!alarmCollapse.chang_alarm">
                      <table v-if="processInfoData.alarm_data.chang_alarm && processInfoData.alarm_data.chang_alarm.length" class="mc-table mc-table--check">
                        <thead>
                          <tr>
                            <th style="width:50%">标签</th>
                            <th>值</th>
                          </tr>
                        </thead>
                        <tbody>
                          <tr v-for="(item, i) in processInfoData.alarm_data.chang_alarm" :key="i">
                            <td class="mc-table__mono">{{ item.key }}</td>
                            <td class="mc-table__mono mc-process-val">{{ item.value }}</td>
                          </tr>
                        </tbody>
                      </table>
                      <div v-else class="mc-log-state mc-log-state--more">无数据</div>
                    </div>
                  </div>
                  <div class="mc-process-group">
                    <div class="mc-process-group__title mc-process-group__title--toggle" @click="alarmCollapse.alarm = !alarmCollapse.alarm">
                      <span class="mc-process-group__arrow" :class="{ 'is-collapsed': alarmCollapse.alarm }">▾</span>
                      实时数据 (alarm_data)
                    </div>
                    <div v-show="!alarmCollapse.alarm">
                      <table v-if="processInfoData.alarm_data.alarm && processInfoData.alarm_data.alarm.length" class="mc-table mc-table--check">
                        <thead>
                          <tr>
                            <th style="width:50%">标签</th>
                            <th>值</th>
                          </tr>
                        </thead>
                        <tbody>
                          <tr v-for="(item, i) in processInfoData.alarm_data.alarm" :key="i">
                            <td class="mc-table__mono">{{ item.key }}</td>
                            <td class="mc-table__mono mc-process-val">{{ item.value }}</td>
                          </tr>
                        </tbody>
                      </table>
                      <div v-else class="mc-log-state mc-log-state--more">无数据</div>
                    </div>
                  </div>
                </div>
                <!-- 状态字段分组 -->
                <div class="mc-process-groups">
                  <div v-for="group in processInfoData.groups" :key="group.name" class="mc-process-group">
                    <div class="mc-process-group__title">{{ group.name }}</div>
                    <table class="mc-table mc-table--check">
                      <thead>
                        <tr>
                          <th style="width:30%">字段</th>
                          <th>值</th>
                        </tr>
                      </thead>
                      <tbody>
                        <template v-for="f in group.fields" :key="f.key">
                          <tr>
                            <td class="mc-table__mono">{{ f.label }}</td>
                            <td class="mc-table__mono mc-process-val" v-if="!f.child">{{ f.value }}</td>
                            <td class="mc-process-val" v-else>
                              <span class="mc-process-val__count">共 {{ f.child.values.length }} 条 ▾</span>
                            </td>
                          </tr>
                          <tr v-if="f.child && f.child.values && f.child.values.length">
                            <td colspan="2" class="mc-table__child-cell">
                              <table class="mc-table mc-table--check mc-table--child">
                                <thead>
                                  <tr>
                                    <th v-for="(t, i) in f.child.title" :key="i">{{ t }}</th>
                                  </tr>
                                </thead>
                                <tbody>
                                  <tr v-for="(row, ri) in f.child.values" :key="ri">
                                    <td v-for="(v, ci) in row" :key="ci" class="mc-table__mono">{{ v }}</td>
                                  </tr>
                                </tbody>
                              </table>
                            </td>
                          </tr>
                        </template>
                      </tbody>
                    </table>
                  </div>
                </div>
              </div>
            </template>

            <!-- 日志查看结果 -->
            <template v-else-if="currentOp === 'view_logs'">
              <div class="mc-log-result">
                <div v-if="logLoading" class="mc-log-state">
                  <el-icon class="is-loading"><Loading /></el-icon>
                  <span>正在加载日志...</span>
                </div>
                <div v-else-if="logErrorMsg" class="mc-log-state mc-log-state--err">
                  <el-icon><Warning /></el-icon>
                  <span>{{ logErrorMsg }}</span>
                </div>
                <div v-else-if="!logHasSearched" class="mc-log-state">
                  <span>请先在顶部选择站点，再点击「搜索日志」</span>
                </div>
                <div v-else-if="logAllLogs.length === 0" class="mc-log-state">
                  <el-icon><CircleClose /></el-icon>
                  <span>该站暂无日志</span>
                </div>
                <el-scrollbar
                  v-else
                  ref="logScrollbarRef"
                  height="100%"
                  class="mc-log-scrollbar"
                  @scroll="handleLogScroll"
                >
                  <div class="mc-log-list">
                    <div class="mc-log-count">共 {{ logAllLogs.length }} 条 · 已显示 {{ logDisplayLogs.length }} 条</div>
                    <div
                      v-for="(log, index) in logDisplayLogs"
                      :key="index"
                      class="mc-log-item"
                    >
                      <span class="mc-log-time">{{ formatLogTime(log.time) }}</span>
                      <span class="mc-log-msg">{{ log.msg }}</span>
                    </div>
                    <div v-if="logLoadingMore" class="mc-log-state mc-log-state--more">
                      <el-icon class="is-loading"><Loading /></el-icon>
                      <span>加载更多...</span>
                    </div>
                    <div v-else-if="!logHasMore && logAllLogs.length > logBatchSize" class="mc-log-state mc-log-state--more">
                      <span>— 已加载全部日志 —</span>
                    </div>
                  </div>
                </el-scrollbar>
              </div>
            </template>

            <!-- 错误日志结果 -->
            <template v-else-if="currentOp === 'view_error_logs'">
              <div class="mc-log-result">
                <div v-if="errorLogLoading" class="mc-log-state">
                  <el-icon class="is-loading"><Loading /></el-icon>
                  <span>正在获取错误日志...</span>
                </div>
                <div v-else-if="!errorLogHasSearched" class="mc-log-state">
                  <span>点击「获取错误日志」查看各站错误信息</span>
                </div>
                <div v-else-if="errorLogData.length === 0" class="mc-log-state">
                  <el-icon><CircleClose /></el-icon>
                  <span>暂无错误日志</span>
                </div>
                <el-scrollbar v-else height="100%" class="mc-log-scrollbar">
                  <div class="mc-log-list">
                    <div class="mc-err-toolbar">
                      <span class="mc-err-toolbar__count">
                        共 {{ errorLogFilteredData.length }} 个站 · {{ errorLogFilteredCount }} 条错误
                        <span v-if="errorLogFilter" class="mc-err-toolbar__filtered">（已筛选，共 {{ errorLogData.length }} 个站 · {{ errorLogTotalCount }} 条）</span>
                      </span>
                      <el-select
                        v-model="errorLogFilter"
                        filterable
                        clearable
                        placeholder="筛选站"
                        class="mc-err-toolbar__select"
                        size="small"
                      >
                        <el-option v-for="g in errorLogData" :key="g.station_id" :label="g.station_id" :value="g.station_id" />
                      </el-select>
                    </div>
                    <div
                      v-for="(group, gi) in errorLogFilteredData"
                      :key="gi"
                      class="mc-err-group"
                    >
                      <div
                        class="mc-err-group__head"
                        :class="{ 'is-empty': !group.log || group.log.length === 0 }"
                        @click="toggleErrorLogCollapse(group.station_id)"
                      >
                        <span class="mc-err-group__arrow" :class="{ 'is-collapsed': errorLogCollapse[group.station_id] }">▾</span>
                        <span class="mc-err-group__id">{{ group.station_id }}</span>
                        <span class="mc-err-group__count">{{ (group.log || []).length }} 条</span>
                      </div>
                      <div v-show="!errorLogCollapse[group.station_id]" class="mc-err-group__body">
                        <div v-if="!group.log || group.log.length === 0" class="mc-log-state mc-log-state--more">
                          <span>无错误</span>
                        </div>
                        <div
                          v-for="(line, li) in (group.log || [])"
                          :key="li"
                          class="mc-err-line"
                        >
                          <span class="mc-err-line__idx">{{ String(li + 1).padStart(3, '0') }}</span>
                          <span class="mc-err-line__msg">{{ line }}</span>
                        </div>
                      </div>
                    </div>
                    <div v-if="errorLogFilteredData.length === 0" class="mc-log-state mc-log-state--more">
                      <span>筛选无结果</span>
                    </div>
                  </div>
                </el-scrollbar>
              </div>
            </template>
          </div>
        </div>
      </section>
    </div>
  </div>
</template>

<script>
import { getAllStations, restartMeasureProcessOne, restartMeasureProcessAll, checkStationMeterConfig, clearScadaCache, getStationProcessInfo, getErrorLog, clearErrorLog } from '@/api/configUtils/measureController'
import { getMeterLogs, clearMeterLogs } from '@/api/configUtils/config'
import { RefreshRight, View, Warning, Search, RefreshLeft, Download, Loading, CircleClose } from '@element-plus/icons-vue'

/* 合并到「站点工具」界面、共用顶部站点选择的四个页签 */
const TOOL_KEYS = ['restart_one', 'check_config', 'process_info', 'view_logs']

export default {
  name: 'MeasureControllerOp',
  components: { RefreshRight, View, Warning, Search, RefreshLeft, Download, Loading, CircleClose },
  data() {
    return {
      stationOptions: [],
      /* 站点工具四个页签共用同一个选中站点 */
      stationId: '',
      toolTab: 'restart_one',
      currentOp: 'restart_one',
      restartOneLoading: false,
      restartOneResult: [],
      restartAllLoading: false,
      restartAllResult: [],
      checkLoading: false,
      checkResultData: null,
      clearCacheLoading: false,
      clearCacheResult: '',
      processInfoLoading: false,
      processInfoData: null,
      alarmCollapse: { chang_alarm: false, alarm: false },
      logLoading: false,
      logLoadingMore: false,
      logHasSearched: false,
      logErrorMsg: '',
      logAllLogs: [],
      logDisplayLogs: [],
      logBatchSize: 200,
      logCurrentEnd: 0,
      errorLogLoading: false,
      errorLogClearLoading: false,
      errorLogHasSearched: false,
      errorLogData: [],
      errorLogCollapse: {},
      errorLogFilter: '',
      checkItemOptions: [
        { key: 'config_check', name: '配置json格式检测' },
        { key: 'meter_config', name: '计量配置静态检测' },
        { key: 'plan_columns', name: '计划表列检测' },
        { key: 'result_columns', name: '结果表列检测' },
        { key: 'daunit_tag', name: '点表检测' },
        { key: 'base_tongdao', name: '通道号检测' }
      ],
      checkItems: ['config_check', 'meter_config', 'plan_columns', 'result_columns', 'daunit_tag', 'base_tongdao'],
      checkAllItems: true,
      checkResultOrder: ['config_check', 'meter_config', 'plan_columns', 'result_columns', 'daunit_tag', 'base_tongdao']
    }
  },
  computed: {
    operations() {
      return [
        { key: 'restart_one', name: '重启单个计量站', desc: '重启指定站进程', icon: '↻', color: '#d97706', soft: 'rgba(217,119,6,.12)', tag: 'RESTART', endpoint: 'restart_measure_process_one' },
        { key: 'restart_all', name: '重启全部计量站', desc: '批量重启所有站', icon: '⏻', color: '#dc2626', soft: 'rgba(220,38,38,.12)', tag: 'RESTART ALL', endpoint: 'restart_measure_process_all' },
        { key: 'check_config', name: '计量配置检查', desc: '解析格式校验', icon: '◎', color: '#0891b2', soft: 'rgba(8,145,178,.12)', tag: 'CHECK', endpoint: 'check_station_meter_config' },
        { key: 'clear_cache', name: '清空scada缓存', desc: '清理etag与对象缓存', icon: '⟳', color: '#7c3aed', soft: 'rgba(124,58,237,.12)', tag: 'CACHE', endpoint: 'clear_scada_cache' },
        { key: 'process_info', name: '获取进程信息', desc: '查看站进程状态', icon: '⌬', color: '#059669', soft: 'rgba(5,150,105,.12)', tag: 'PROCESS', endpoint: 'get_station_process_info' },
        { key: 'view_logs', name: '日志查看', desc: '查看站运行日志', icon: '≡', color: '#0891b2', soft: 'rgba(8,145,178,.12)', tag: 'LOGS', endpoint: 'get_meter_logs' },
        { key: 'view_error_logs', name: '查看错误日志', desc: '查看各站错误日志', icon: '!', color: '#dc2626', soft: 'rgba(220,38,38,.12)', tag: 'ERROR LOG', endpoint: 'get_error_log' }
      ]
    },
    activeOp() {
      return this.operations.find(o => o.key === this.currentOp)
    },
    /* 合并后的站点工具：四个页签共用顶部选中的站点 */
    isToolOp() {
      return TOOL_KEYS.includes(this.currentOp)
    },
    toolTabs() {
      return this.operations.filter(o => TOOL_KEYS.includes(o.key))
    },
    navItems() {
      const toolGroup = { key: 'station_tools', name: '站点工具', desc: '重启·检查·进程·日志', icon: '⌘', color: '#b45309', soft: 'rgba(180,83,9,.12)' }
      return [toolGroup, ...this.operations.filter(o => !TOOL_KEYS.includes(o.key))]
    },
    activeNavKey() {
      return this.isToolOp ? 'station_tools' : this.currentOp
    },
    activeColor() {
      const map = { restart_one: 'amber', restart_all: 'red', check_config: 'cyan', clear_cache: 'purple', process_info: 'green', view_logs: 'cyan', view_error_logs: 'red' }
      return map[this.currentOp] || 'cyan'
    },
    currentResultData() {
      return this.currentOp === 'restart_one' ? this.restartOneResult : this.restartAllResult
    },
    hasResult() {
      if (this.currentOp === 'restart_one') return this.restartOneResult.length > 0
      if (this.currentOp === 'restart_all') return this.restartAllResult.length > 0
      if (this.currentOp === 'check_config') return !!this.checkResultData
      if (this.currentOp === 'clear_cache') return !!this.clearCacheResult
      if (this.currentOp === 'process_info') return !!this.processInfoData
      if (this.currentOp === 'view_logs') return this.logHasSearched
      if (this.currentOp === 'view_error_logs') return this.errorLogHasSearched
      return false
    },
    currentStationId() {
      if (this.isToolOp) return this.stationId
      if (this.currentOp === 'view_error_logs') return this.errorLogFilter
      return ''
    },
    resultStatusText() {
      if (this.currentOp === 'restart_one' && this.restartOneResult.length) return `OK · ${this.restartOneResult.length} RECORD`
      if (this.currentOp === 'restart_all' && this.restartAllResult.length) return `OK · ${this.restartAllResult.length} RECORDS`
      if (this.currentOp === 'check_config' && this.checkResultData) {
        const list = this.checkResultList
        const pass = list.filter(i => i.result === true).length
        const fail = list.filter(i => i.result === false).length
        return `DONE · ${pass} PASS / ${fail} FAIL`
      }
      if (this.currentOp === 'clear_cache' && this.clearCacheResult) return 'DONE'
      if (this.currentOp === 'process_info' && this.processInfoData) {
        return this.processInfoData.alive === false ? 'OFFLINE' : 'ONLINE'
      }
      if (this.currentOp === 'view_logs' && this.logHasSearched) return `LOGS · ${this.logAllLogs.length} ENTRIES`
      if (this.currentOp === 'view_error_logs' && this.errorLogHasSearched) {
        const total = this.errorLogData.reduce((s, g) => s + (g.log?.length || 0), 0)
        const st = this.errorLogData.length
        return total === 0 ? `OK · 0 ERROR` : `ERROR · ${st} STATIONS · ${total} ENTRIES`
      }
      return 'IDLE'
    },
    resultDotClass() {
      if (this.restartOneLoading || this.restartAllLoading || this.checkLoading || this.clearCacheLoading || this.processInfoLoading || this.logLoading || this.errorLogLoading) return 'blink'
      if (this.hasResult) {
        if (this.currentOp === 'check_config' && this.checkResultData) {
          return this.checkResultList.some(i => i.result === false) ? 'err' : 'on'
        }
        if (this.currentOp === 'process_info' && this.processInfoData && this.processInfoData.alive === false) return 'err'
        return 'on'
      }
      return 'off'
    },
    logHasMore() {
      return this.logCurrentEnd < this.logAllLogs.length
    },
    errorLogTotalCount() {
      return this.errorLogData.reduce((s, g) => s + (g.log?.length || 0), 0)
    },
    errorLogFilteredData() {
      if (!this.errorLogFilter) return this.errorLogData
      return this.errorLogData.filter(g => g.station_id === this.errorLogFilter)
    },
    errorLogFilteredCount() {
      return this.errorLogFilteredData.reduce((s, g) => s + (g.log?.length || 0), 0)
    },
    checkResultList() {
      if (!this.checkResultData) return []
      return this.checkResultOrder
        .filter(key => this.checkResultData[key])
        .map(key => {
          const raw = this.checkResultData[key]
          let status = 'pending'
          let icon = '○'
          if (raw.result === true) { status = 'pass'; icon = '✓' }
          else if (raw.result === false) { status = 'fail'; icon = '✗' }
          return { key, ...raw, status, icon }
        })
    }
  },
  mounted() {
    this.loadStations()
  },
  methods: {
    selectToolTab(key) {
      this.currentOp = key
      this.toolTab = key
    },
    handleNavClick(item) {
      if (item.key === 'station_tools') {
        this.currentOp = this.toolTab
        return
      }
      this.currentOp = item.key
    },
    navAccent(item) {
      if (item.key === 'station_tools' && this.isToolOp && this.activeOp) return this.activeOp.color
      return item.color
    },
    navSoft(item) {
      if (item.key === 'station_tools' && this.isToolOp && this.activeOp) return this.activeOp.soft
      return item.soft
    },
    async loadStations() {
      try {
        const res = await getAllStations()
        const list = Array.isArray(res) ? res : []
        this.stationOptions = list.map(item => item.object_id).filter(Boolean)
      } catch (e) {
        this.$message.error('获取站列表失败')
      }
    },
    async clearResult() {
      const stationId = this.currentStationId
      this.restartOneResult = []
      this.restartAllResult = []
      this.checkResultData = null
      this.clearCacheResult = ''
      this.processInfoData = null
      this.logHasSearched = false
      this.logErrorMsg = ''
      this.logAllLogs = []
      this.logDisplayLogs = []
      this.logCurrentEnd = 0
      this.errorLogHasSearched = false
      this.errorLogData = []
      this.errorLogCollapse = {}
      this.errorLogFilter = ''
      if (!stationId) return
      try {
        await clearMeterLogs(stationId)
        this.$message.success('已清除该站后端日志缓存')
      } catch (e) {
        this.$message.error('清除后端日志缓存失败')
      }
    },
    async handleLogSearch() {
      if (!this.stationId) return
      this.logLoading = true
      this.logErrorMsg = ''
      this.logHasSearched = true
      this.logAllLogs = []
      this.logDisplayLogs = []
      this.logCurrentEnd = 0
      try {
        const data = await getMeterLogs(this.stationId)
        this.logAllLogs = Array.isArray(data) ? data : (data?.list || [])
        this.loadMoreLogs()
      } catch (err) {
        this.logErrorMsg = err.message || '获取日志失败'
        this.$message.error(this.logErrorMsg)
      } finally {
        this.logLoading = false
      }
    },
    loadMoreLogs() {
      const nextEnd = Math.min(this.logCurrentEnd + this.logBatchSize, this.logAllLogs.length)
      if (nextEnd <= this.logCurrentEnd) return
      this.logLoadingMore = true
      this.$nextTick(() => {
        const batch = this.logAllLogs.slice(this.logCurrentEnd, nextEnd)
        this.logDisplayLogs.push(...batch)
        this.logCurrentEnd = nextEnd
        this.logLoadingMore = false
      })
    },
    handleLogScroll({ scrollTop, scrollHeight, clientHeight }) {
      if (!this.logHasMore || this.logLoadingMore) return
      if (scrollTop + clientHeight >= scrollHeight - 50) {
        this.loadMoreLogs()
      }
    },
    handleLogClear() {
      this.logAllLogs = []
      this.logDisplayLogs = []
      this.logHasSearched = false
      this.logErrorMsg = ''
      this.logCurrentEnd = 0
    },
    handleLogExport() {
      if (!this.logDisplayLogs.length) return
      const lines = this.logDisplayLogs.map(log =>
        `[${this.formatLogTime(log.time)}] ${log.msg}`
      )
      const content = lines.join('\n')
      const blob = new Blob([content], { type: 'text/plain;charset=utf-8' })
      const url = URL.createObjectURL(blob)
      const a = document.createElement('a')
      a.href = url
      a.download = `${this.stationId}_log_${Date.now()}.txt`
      a.click()
      URL.revokeObjectURL(url)
    },
    formatLogTime(ms) {
      if (!ms && ms !== 0) return '-'
      const d = new Date(Number(ms))
      if (isNaN(d.getTime())) return String(ms)
      const pad = (n, w = 2) => String(n).padStart(w, '0')
      return `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())} ${pad(d.getHours())}:${pad(d.getMinutes())}:${pad(d.getSeconds())}.${pad(d.getMilliseconds(), 3)}`
    },
    async handleGetErrorLog() {
      this.errorLogLoading = true
      this.errorLogHasSearched = true
      this.errorLogData = []
      this.errorLogCollapse = {}
      this.errorLogFilter = ''
      try {
        const res = await getErrorLog()
        this.errorLogData = Array.isArray(res) ? res : []
        this.errorLogCollapse = this.errorLogData.reduce((m, g) => {
          m[g.station_id] = true
          return m
        }, {})
      } catch (e) {
        this.$message.error(`获取错误日志失败：${e.message || e}`)
      } finally {
        this.errorLogLoading = false
      }
    },
    async handleClearErrorLog() {
      try {
        await this.$confirm('确认清空全部计量站的错误日志？', '提示', { type: 'warning' })
      } catch { return }
      this.errorLogClearLoading = true
      try {
        await clearErrorLog()
        this.errorLogData = []
        this.errorLogCollapse = {}
        this.errorLogFilter = ''
        this.$message.success('错误日志已清空')
      } catch (e) {
        this.$message.error(`清空失败：${e.message || e}`)
      } finally {
        this.errorLogClearLoading = false
      }
    },
    toggleErrorLogCollapse(stationId) {
      const m = { ...this.errorLogCollapse }
      if (m[stationId]) {
        delete m[stationId]
      } else {
        m[stationId] = true
      }
      this.errorLogCollapse = m
    },
    async handleClearCache() {
      this.clearCacheLoading = true
      this.clearCacheResult = ''
      try {
        await clearScadaCache()
        this.clearCacheResult = 'scada缓存已清空'
        this.$message.success('缓存清空成功')
      } catch (e) {
        this.clearCacheResult = `清空失败：${e.message || e}`
        this.$message.error(this.clearCacheResult)
      } finally {
        this.clearCacheLoading = false
      }
    },
    async handleProcessInfo() {
      if (!this.stationId) return
      this.processInfoLoading = true
      this.processInfoData = null
      try {
        const res = await getStationProcessInfo(this.stationId)
        this.processInfoData = res || { alive: false, msg: '无返回数据' }
      } catch (e) {
        this.$message.error(`获取失败：${e.message || e}`)
      } finally {
        this.processInfoLoading = false
      }
    },
    handleCheckAllChange(val) {
      this.checkItems = val ? this.checkItemOptions.map(o => o.key) : []
    },
    handleCheckItemsChange(val) {
      this.checkAllItems = val.length === this.checkItemOptions.length
    },
    async handleRestartOne() {
      if (!this.stationId) return
      try {
        await this.$confirm(`确认重启计量站「${this.stationId}」？`, '提示', { type: 'warning' })
      } catch { return }
      this.restartOneLoading = true
      this.restartOneResult = []
      try {
        const res = await restartMeasureProcessOne(this.stationId)
        const list = Array.isArray(res) ? res : []
        this.restartOneResult = list.map(item => ({
          station_id: item.station_id || '',
          pid: item.pid || ''
        }))
        this.$message.success('重启成功')
      } catch (e) {
        this.$message.error(`重启失败：${e.message || e}`)
      } finally {
        this.restartOneLoading = false
      }
    },
    async handleRestartAll() {
      try {
        await this.$confirm('确认重启全部计量站？此操作影响范围较大。', '提示', { type: 'warning' })
      } catch { return }
      this.restartAllLoading = true
      this.restartAllResult = []
      try {
        const res = await restartMeasureProcessAll()
        const list = Array.isArray(res) ? res : []
        this.restartAllResult = list.map(item => ({
          station_id: item.station_id || '',
          pid: item.pid || ''
        }))
        this.$message.success(`全部重启成功（${this.restartAllResult.length} 个站）`)
      } catch (e) {
        this.$message.error(`重启失败：${e.message || e}`)
      } finally {
        this.restartAllLoading = false
      }
    },
    async handleCheckConfig() {
      if (!this.stationId || this.checkItems.length === 0) return
      this.checkLoading = true
      this.checkResultData = null
      try {
        const res = await checkStationMeterConfig(this.stationId, this.checkItems)
        this.checkResultData = res || {}
      } catch (e) {
        this.$message.error(`检查失败：${e.message || e}`)
      } finally {
        this.checkLoading = false
      }
    }
  }
}
</script>

<style scoped>
.mc-panel {
  --mono: 'JetBrains Mono', 'Cascadia Code', 'Fira Code', 'Consolas', 'Courier New', monospace;
  /* === 黄铜测站主题：暖砂纸 + 深炭咖 + 黄铜/氧化青 === */
  --bg: #f3eee1;
  --panel: #fdfaf2;
  --panel-warm: #faf6ec;
  --line: #e4d9c2;
  --line-soft: #ece2c9;
  --ink-1: #2b2317;
  --ink-2: #5d4f3a;
  --ink-3: #97815c;
  --amber: #b45309;
  --red: #b91c1c;
  --cyan: #0f766e;
  --green: #15803d;
  /* === 输出结果区：暖纸工程账本风格（与外壳同族深化） === */
  --term-bg: #fbf7ec;
  --term-fg: #2b2317;
  --term-dim: #8a7a5e;
  --term-line: #e6dcc3;
  --term-accent: #0f766e;
  --term-amber: #b45309;
  --term-red: #b91c1c;
  --term-green: #15803d;
  --term-blue: #1e40af;
  --term-head-bg: #f1e7cd;
  --term-head-fg: #43351f;
  --term-stripe: #f6efdd;
  padding: 0;
  background-color: var(--bg);
  /* 细点阵纸纹 */
  background-image: radial-gradient(rgba(120, 96, 60, .055) 1px, transparent 1px);
  background-size: 22px 22px;
  height: 100%;
  display: flex;
  flex-direction: column;
  font-size: 14px;
  color: var(--ink-1);
}

/* === 头部条：深炭咖锚点 === */
.mc-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 14px 24px;
  background: linear-gradient(to right, #26201a, #2e251c 70%, #26201a);
  border-bottom: 2px solid #b45309;
  flex-shrink: 0;
}
.mc-header__left { display: flex; align-items: baseline; gap: 10px; }
.mc-header__dot {
  width: 8px; height: 8px; border-radius: 50%;
  display: inline-block; transform: translateY(-1px);
  background: #8a7a63;
}
.mc-header__dot--amber { background: #f59e0b; box-shadow: 0 0 8px rgba(245,158,11,.65); }
.mc-header__dot--red { background: #ef4444; box-shadow: 0 0 8px rgba(239,68,68,.65); }
.mc-header__dot--cyan { background: #2dd4bf; box-shadow: 0 0 8px rgba(45,212,191,.65); }
.mc-header__dot--purple { background: #a78bfa; box-shadow: 0 0 8px rgba(167,139,250,.65); }
.mc-header__dot--green { background: #34d399; box-shadow: 0 0 8px rgba(52,211,153,.65); }
.mc-header__title { font-size: 16px; font-weight: 700; letter-spacing: 1px; margin: 0; color: #f5eddc; }
.mc-header__sub { font-family: var(--mono); font-size: 10px; letter-spacing: 2px; color: #a08d6f; text-transform: uppercase; }
.mc-header__right { display: flex; align-items: center; gap: 16px; }
.mc-header__meta {
  font-family: var(--mono); font-size: 11px; color: #c9b892; letter-spacing: 1px;
  border: 1px solid #4a3d2c; border-radius: 3px; padding: 2px 8px;
  background: rgba(245, 237, 220, .05);
}

/* === 主体 === */
.mc-body { flex: 1; display: flex; min-height: 0; }

/* === 左侧：奶油纸指令栏 === */
.mc-aside {
  width: 280px; flex-shrink: 0;
  background: var(--panel-warm);
  border-right: 1px solid var(--line);
  display: flex; flex-direction: column;
  padding: 16px 0;
}
.mc-aside__label {
  font-family: var(--mono); font-size: 10px; letter-spacing: 2px;
  color: var(--ink-3); text-transform: uppercase;
  padding: 0 20px 12px;
  border-bottom: 1px solid var(--line-soft);
}
.mc-nav { flex: 1; padding: 8px 12px; display: flex; flex-direction: column; gap: 6px; }
.mc-nav__item {
  display: flex; align-items: center; gap: 12px;
  padding: 12px 14px;
  border: 1px solid transparent;
  border-radius: 8px;
  background: transparent;
  cursor: pointer;
  text-align: left;
  transition: all .15s ease;
  position: relative;
}
.mc-nav__item:hover { background: #f3ecda; border-color: var(--line-soft); }
.mc-nav__item--active {
  background: var(--accent-soft, #f3ecda);
  border-color: color-mix(in srgb, var(--accent, var(--line)) 35%, transparent);
}
.mc-nav__item--active::before {
  content: ''; position: absolute; left: 0; top: 8px; bottom: 8px; width: 3px;
  background: var(--accent, var(--ink-3)); border-radius: 0 3px 3px 0;
}
.mc-nav__icon {
  width: 28px; height: 28px; flex-shrink: 0;
  display: flex; align-items: center; justify-content: center;
  font-size: 16px; font-weight: 700;
  border: 1px solid color-mix(in srgb, var(--accent, var(--line)) 40%, transparent);
  border-radius: 6px;
  color: var(--accent, var(--ink-2));
  background: #fffdf6;
}
.mc-nav__text { display: flex; flex-direction: column; gap: 2px; flex: 1; }
.mc-nav__name { font-size: 13px; font-weight: 600; color: var(--ink-1); }
.mc-nav__desc { font-size: 11px; color: var(--ink-3); }
.mc-nav__arrow { font-size: 12px; color: var(--accent, var(--ink-3)); }
.mc-aside__footer {
  padding: 12px 20px 0;
  border-top: 1px solid var(--line-soft);
  display: flex; flex-direction: column; gap: 6px;
}
.mc-aside__tag {
  font-family: var(--mono); font-size: 10px; letter-spacing: 1px;
  color: var(--ink-3); align-self: flex-start;
  border: 1px solid #dcccaa; border-radius: 3px; padding: 1px 6px;
  background: #fffdf6;
}
.mc-aside__hint { font-size: 11px; color: var(--ink-3); }

/* === 右侧 === */
.mc-main { flex: 1; display: flex; flex-direction: column; min-width: 0; }

/* 右上：配置区（纸面 + 黄铜细节） */
.mc-config {
  background: var(--panel);
  border-bottom: 1px solid var(--line);
  padding: 20px 24px;
  flex-shrink: 0;
}
.mc-config__bar { display: flex; align-items: center; gap: 12px; margin-bottom: 20px; }
.mc-config__chip {
  font-family: var(--mono); font-size: 10px; font-weight: 700; letter-spacing: 1.5px;
  color: #fff; padding: 3px 10px; border-radius: 3px;
  box-shadow: 0 1px 2px rgba(43, 35, 23, .18);
}
.mc-config__title { font-size: 16px; font-weight: 700; margin: 0; color: var(--ink-1); letter-spacing: .5px; }
.mc-config__path { font-family: var(--mono); font-size: 11px; color: var(--ink-3); margin-left: auto; }

/* === 站点工具：顶部共享站点选择 + 页签 === */
.mc-tool-head { display: flex; flex-direction: column; gap: 14px; margin-bottom: 18px; }
.mc-tool-head__row { display: flex; align-items: center; gap: 14px; }
.mc-tool-head__select { width: 300px; flex-shrink: 0; }
.mc-tool-head__select :deep(.el-select__wrapper) {
  border-radius: 4px; box-shadow: 0 0 0 1px #d9cbaa inset;
  background: #fffdf6;
}
.mc-tool-head__select :deep(.el-select__wrapper.is-focused) {
  box-shadow: 0 0 0 2px var(--amber) inset;
}
.mc-tool-head__state {
  font-family: var(--mono); font-size: 12px; color: var(--ink-2);
  letter-spacing: .5px; padding: 2px 10px; border-radius: 3px;
  background: var(--line-soft); border: 1px solid var(--line);
}
.mc-tool-head__state.is-empty { color: var(--red); border-color: #e5c3b6; background: #fbf0da; }
.mc-tabs { display: flex; flex-wrap: wrap; gap: 6px; border-bottom: 1px solid var(--line); }
.mc-tabs__item {
  display: flex; align-items: center; gap: 8px;
  margin-bottom: -1px; padding: 9px 16px 10px;
  border: 1px solid transparent; border-bottom: none;
  border-radius: 6px 6px 0 0;
  background: transparent; cursor: pointer; position: relative;
  font-family: inherit; transition: all .15s ease;
}
.mc-tabs__item:hover { background: #f3ecda; border-color: var(--line-soft); }
.mc-tabs__item--active {
  background: var(--panel); border-color: var(--line);
}
.mc-tabs__item--active::after {
  content: ''; position: absolute; left: 10px; right: 10px; bottom: -1px; height: 2px;
  background: var(--accent, var(--amber)); border-radius: 2px;
}
.mc-tabs__icon { font-size: 14px; font-weight: 700; color: var(--accent, var(--ink-3)); }
.mc-tabs__name { font-size: 13px; font-weight: 600; color: var(--ink-1); }
.mc-tabs__desc { font-size: 11px; color: var(--ink-3); }

.mc-config__form { display: flex; flex-direction: column; gap: 16px; }
.mc-field { display: flex; align-items: center; gap: 16px; }
.mc-field__label {
  font-size: 12px; font-weight: 600; letter-spacing: .5px;
  color: var(--ink-2); width: 64px; flex-shrink: 0;
}
.mc-field__input { flex: 1; max-width: 420px; }
.mc-field__input :deep(.el-select__wrapper) {
  border-radius: 4px; box-shadow: 0 0 0 1px #d9cbaa inset;
  background: #fffdf6;
}
.mc-field__input :deep(.el-select__wrapper.is-focused) {
  box-shadow: 0 0 0 2px var(--amber) inset;
}
.mc-field--notice {
  background: #fbf0da; border: 1px solid #e8cf9f; border-radius: 6px;
  padding: 10px 14px; color: #8a5a12; font-size: 13px;
}
.mc-field__icon { color: var(--amber); margin-right: 6px; }
.mc-config__action { display: flex; justify-content: flex-start; padding-top: 4px; }
.mc-btn { font-weight: 600; letter-spacing: .3px; }
.mc-btn--warn { --el-button-bg-color: var(--amber); --el-button-border-color: var(--amber); --el-button-hover-bg-color: #92400e; --el-button-hover-border-color: #92400e; }
.mc-btn--danger { --el-button-bg-color: var(--red); --el-button-border-color: var(--red); --el-button-hover-bg-color: #991b1b; --el-button-hover-border-color: #991b1b; }
.mc-btn--info { --el-button-bg-color: var(--cyan); --el-button-border-color: var(--cyan); --el-button-hover-bg-color: #115e59; --el-button-hover-border-color: #115e59; }
.mc-btn--purple { --el-button-bg-color: #6d28d9; --el-button-border-color: #6d28d9; --el-button-hover-bg-color: #5b21b6; --el-button-hover-border-color: #5b21b6; }

/* 右下：结果区（工程账本风：暖纸 + 深墨 + 琥珀/青绿强调） */
.mc-result {
  flex: 1; min-height: 0;
  background: var(--term-bg);
  display: flex; flex-direction: column;
  font-family: var(--mono);
  background-image:
    linear-gradient(to right, rgba(13,79,79,.025) 1px, transparent 1px),
    linear-gradient(to bottom, rgba(13,79,79,.025) 1px, transparent 1px);
  background-size: 24px 24px;
}
.mc-result__bar {
  display: flex; align-items: center; gap: 12px;
  padding: 12px 22px;
  border-bottom: 2px solid var(--term-head-bg);
  flex-shrink: 0;
  background: linear-gradient(to right, var(--term-head-bg), transparent 60%);
}
.mc-result__dot { width: 9px; height: 9px; border-radius: 50%; flex-shrink: 0; }
.mc-result__dot.off { background: #b3a99a; }
.mc-result__dot.on { background: var(--term-green); box-shadow: 0 0 0 3px rgba(21,128,61,.18); }
.mc-result__dot.blink { background: var(--term-amber); animation: mc-blink 1s steps(2) infinite; }
@keyframes mc-blink { 50% { opacity: .25; } }
.mc-result__title {
  font-size: 16px; font-weight: 800; letter-spacing: 2px; color: var(--term-head-fg);
  text-transform: uppercase;
  position: relative; padding-left: 4px;
}
.mc-result__title::before {
  content: ''; position: absolute; left: -6px; top: 3px; bottom: 3px; width: 3px;
  background: var(--term-amber); border-radius: 2px;
}
.mc-result__status {
  font-size: 14px; color: var(--term-accent); margin-left: auto; letter-spacing: 1.5px;
  font-weight: 700; padding: 2px 10px;
  background: rgba(13,79,79,.08); border-radius: 3px;
}
.mc-result__clear {
  background: transparent; border: 1px solid var(--term-line);
  color: var(--term-dim); font-family: var(--mono);
  font-size: 13px; padding: 3px 10px; border-radius: 3px;
  cursor: pointer; letter-spacing: .5px;
  transition: all .15s;
}
.mc-result__clear:hover { color: var(--term-red); border-color: var(--term-red); background: rgba(185,28,28,.06); }
.mc-result__body { flex: 1; overflow: auto; padding: 18px 22px; }
.mc-result__empty { display: flex; align-items: center; justify-content: center; height: 100%; }
.mc-result__placeholder { color: var(--term-dim); font-size: 16px; letter-spacing: 1.5px; }
.mc-result__scroll { display: flex; flex-direction: column; gap: 0; }
.mc-result__alert {
  display: flex; align-items: center; gap: 12px;
  padding: 14px 18px; border-radius: 6px; font-size: 16px;
}
.mc-result__alert.success { background: rgba(21,128,61,.08); border: 1px solid rgba(21,128,61,.25); color: var(--term-green); }
.mc-result__alert.error { background: rgba(185,28,28,.08); border: 1px solid rgba(185,28,28,.25); color: var(--term-red); }
.mc-result__alert-icon { font-size: 22px; }
.mc-result__alert-text { font-family: var(--mono); font-weight: 600; }

/* 表格 — 工程账本风：奶油表头、斑马行、深墨字 */
.mc-table { width: 100%; border-collapse: collapse; font-size: 15px; }
.mc-table thead tr { border-bottom: 2px solid var(--term-head-bg); }
.mc-table th {
  text-align: left; padding: 9px 16px;
  font-size: 13px; font-weight: 700; letter-spacing: 1.5px;
  color: var(--term-head-fg); text-transform: uppercase;
  background: var(--term-head-bg);
  border-right: 1px solid #e2dac4;
}
.mc-table th:last-child { border-right: 0; }
.mc-table td {
  padding: 9px 16px;
  border-bottom: 1px solid var(--term-line);
  color: var(--term-fg);
}
.mc-table tbody tr:nth-child(even) { background: var(--term-stripe); }
.mc-table tbody tr:hover { background: rgba(13,79,79,.05); }
.mc-table__idx { color: var(--term-amber); font-weight: 700; }
.mc-table__mono { font-family: var(--mono); }
.mc-table__pid { color: var(--term-blue); font-weight: 600; }

/* 滚动条 */
.mc-result__body::-webkit-scrollbar { width: 10px; height: 10px; }
.mc-result__body::-webkit-scrollbar-track { background: var(--term-stripe); }
.mc-result__body::-webkit-scrollbar-thumb {
  background: #d4c9b0; border-radius: 5px; border: 2px solid var(--term-stripe);
}
.mc-result__body::-webkit-scrollbar-thumb:hover { background: var(--term-amber); }

/* === 检测项多选 === */
.mc-field--col { flex-direction: column; align-items: stretch; gap: 8px; }
.mc-check-items {
  display: flex; align-items: center; flex-wrap: wrap; gap: 8px 16px;
  padding: 10px 14px; border: 1px solid var(--line-soft); border-radius: 6px;
  background: #fafbfc;
}
.mc-check-all { font-weight: 600; color: var(--ink-1); margin-right: 4px; }
.mc-check-group { display: flex; flex-wrap: wrap; gap: 8px 16px; }
.mc-check-group .el-checkbox { margin-right: 0; }

/* === 结果点-错误态 === */
.mc-result__dot.err { background: var(--term-red); box-shadow: 0 0 0 3px rgba(185,28,28,.18); }

/* === 结构化检查结果 === */
.mc-check-result { display: flex; flex-direction: column; gap: 12px; }
.mc-check-item {
  border: 1px solid var(--term-line); border-radius: 6px; overflow: hidden;
  background: var(--term-bg);
  box-shadow: 0 1px 0 rgba(58,48,36,.04);
}
.mc-check-item__head {
  display: flex; align-items: center; gap: 12px;
  padding: 11px 16px; font-size: 16px;
  border-left: 4px solid var(--term-dim);
}
.mc-check-item__head.pass { background: rgba(21,128,61,.06); border-left-color: var(--term-green); border-bottom: 1px solid rgba(21,128,61,.18); }
.mc-check-item__head.fail { background: rgba(185,28,28,.06); border-left-color: var(--term-red); border-bottom: 1px solid rgba(185,28,28,.18); }
.mc-check-item__head.pending { background: var(--term-stripe); border-left-color: var(--term-dim); border-bottom: 1px solid var(--term-line); }
.mc-check-item__icon { font-size: 18px; font-weight: 800; flex-shrink: 0; width: 20px; text-align: center; }
.mc-check-item__head.pass .mc-check-item__icon { color: var(--term-green); }
.mc-check-item__head.fail .mc-check-item__icon { color: var(--term-red); }
.mc-check-item__head.pending .mc-check-item__icon { color: var(--term-dim); }
.mc-check-item__name { font-weight: 700; color: var(--term-head-fg); flex-shrink: 0; font-size: 16px; }
.mc-check-item__msg { color: var(--term-dim); font-size: 15px; }
.mc-check-item__child { padding: 0; }
.mc-table--check { width: 100%; font-size: 15px; }
.mc-table--check th { font-size: 13px; }
.mc-table--check td { padding: 8px 14px; }

/* === 进程信息展示 === */
.mc-process-result { display: flex; flex-direction: column; gap: 16px; }
.mc-process-overview {
  display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px;
}
.mc-process-overview__item {
  background: var(--term-bg); border: 1px solid var(--term-line);
  border-left: 3px solid var(--term-accent);
  border-radius: 6px; padding: 14px 16px; display: flex; flex-direction: column; gap: 6px;
  box-shadow: 0 1px 0 rgba(58,48,36,.04);
}
.mc-process-overview__label { font-size: 13px; letter-spacing: 1.5px; color: var(--term-accent); text-transform: uppercase; font-weight: 700; }
.mc-process-overview__val { font-size: 18px; font-weight: 800; color: var(--term-head-fg); word-break: break-all; }
.mc-process-overview__val.run { color: var(--term-green); }
.mc-process-overview__val.free { color: var(--term-blue); }
.mc-process-overview__val.init, .mc-process-overview__val.start_run { color: var(--term-amber); }

.mc-process-proc {
  border: 1px solid var(--term-line); border-radius: 6px; overflow: hidden;
  background: var(--term-bg);
}
.mc-process-proc__title {
  font-size: 14px; font-weight: 800; letter-spacing: 2px; color: var(--term-head-fg);
  text-transform: uppercase; padding: 9px 16px; background: var(--term-head-bg);
  border-bottom: 2px solid #d4c9b0;
  position: relative; padding-left: 22px;
}
.mc-process-proc__title::before {
  content: ''; position: absolute; left: 12px; top: 8px; bottom: 8px; width: 4px;
  background: var(--term-accent); border-radius: 2px;
}
.mc-process-proc__grid {
  display: grid; grid-template-columns: repeat(3, 1fr); gap: 1px;
  background: var(--term-line);
}
.mc-process-proc__cell {
  background: var(--term-bg); padding: 10px 16px; display: flex; flex-direction: column; gap: 3px;
}
.mc-process-proc__cell:nth-child(even) { background: var(--term-stripe); }
.mc-process-proc__k { font-size: 13px; color: var(--term-dim); letter-spacing: .5px; text-transform: uppercase; font-weight: 600; }
.mc-process-proc__v { font-size: 16px; color: var(--term-fg); font-family: var(--mono); font-weight: 600; }

.mc-process-groups { display: flex; flex-direction: column; gap: 12px; }
.mc-process-group {
  border: 1px solid var(--term-line); border-radius: 6px; overflow: hidden;
  background: var(--term-bg); box-shadow: 0 1px 0 rgba(58,48,36,.04);
}
.mc-process-group__title {
  font-size: 15px; font-weight: 800; color: var(--term-head-fg);
  padding: 10px 16px; background: var(--term-head-bg);
  border-bottom: 2px solid #d4c9b0;
  letter-spacing: 1px; text-transform: uppercase;
  position: relative; padding-left: 22px;
}
.mc-process-group__title::before {
  content: ''; position: absolute; left: 12px; top: 9px; bottom: 9px; width: 4px;
  background: var(--term-amber); border-radius: 2px;
}
.mc-process-group__title--toggle { cursor: pointer; user-select: none; display: flex; align-items: center; gap: 6px; }
.mc-process-group__title--toggle:hover { background: #ebe3cc; }
.mc-process-group__arrow { display: inline-block; transition: transform .18s ease; font-size: 15px; line-height: 1; color: var(--term-amber); }
.mc-process-group__arrow.is-collapsed { transform: rotate(-90deg); }
.mc-process-val { color: var(--term-blue); word-break: break-all; font-weight: 600; }
.mc-process-val__count { color: var(--term-accent); font-size: 15px; font-weight: 700; }
.mc-table__child-cell { padding: 0 !important; background: var(--term-stripe); }
.mc-table--child { width: 100%; font-size: 14px; border: 0; }
.mc-table--child thead th { font-size: 13px; background: var(--term-head-bg); border-bottom: 1px solid var(--term-line); color: var(--term-head-fg); }
.mc-table--child tbody td { padding: 6px 12px; border-top: 1px solid var(--term-line); }
.mc-table--child tbody tr:nth-child(even) { background: var(--term-bg); }

/* === 日志查看展示 === */
.mc-log-result { height: 100%; display: flex; flex-direction: column; }
.mc-log-scrollbar { flex: 1; }
.mc-log-scrollbar :deep(.el-scrollbar__wrap) { overflow-x: hidden; }
.mc-log-state {
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  gap: 12px; padding: 40px 20px; color: var(--term-dim); font-size: 16px;
}
.mc-log-state--err { color: var(--term-red); }
.mc-log-state--more { padding: 14px; font-size: 15px; }
.mc-log-list { padding: 10px 14px; }
.mc-log-count {
  font-size: 14px; color: var(--term-accent); padding: 8px 0 10px;
  border-bottom: 2px solid var(--term-head-bg); margin-bottom: 8px; letter-spacing: 1px;
  font-weight: 700; text-transform: uppercase;
}
.mc-log-item {
  display: flex; gap: 14px; padding: 6px 0;
  border-bottom: 1px dashed var(--term-line); word-break: break-all;
  font-size: 15px; line-height: 1.7;
}
.mc-log-item:nth-child(even) { background: var(--term-stripe); padding-left: 6px; padding-right: 6px; border-radius: 3px; }
.mc-log-time { color: var(--term-blue); flex-shrink: 0; font-size: 14px; min-width: 180px; font-weight: 600; }
.mc-log-msg { color: var(--term-fg); flex: 1; white-space: pre-wrap; }

/* 错误日志分组 */
.mc-err-toolbar {
  display: flex; align-items: center; gap: 12px;
  padding: 8px 0 10px;
  border-bottom: 2px solid var(--term-head-bg); margin-bottom: 8px;
}
.mc-err-toolbar__count {
  font-size: 14px; color: var(--term-accent); letter-spacing: 1px;
  font-weight: 700; text-transform: uppercase; flex: 1;
}
.mc-err-toolbar__filtered {
  font-size: 12px; color: var(--term-dim); font-weight: 400;
  text-transform: none; letter-spacing: 0;
}
.mc-err-toolbar__select { width: 220px; flex-shrink: 0; }
.mc-err-toolbar__select :deep(.el-input__wrapper) {
  background: var(--term-stripe);
  box-shadow: 0 0 0 1px var(--term-line) inset;
}
.mc-err-toolbar__select :deep(.el-input__inner) { color: var(--term-fg); font-size: 14px; }
.mc-err-toolbar__select :deep(.el-input__inner::placeholder) { color: var(--term-dim); }

.mc-err-group {
  margin-bottom: 10px;
  border: 1px solid var(--term-line);
  border-radius: 6px;
  overflow: hidden;
  background: var(--term-stripe);
}
.mc-err-group__head {
  display: flex; align-items: center; gap: 10px;
  padding: 8px 12px; cursor: pointer;
  background: var(--term-head-bg);
  border-bottom: 1px solid var(--term-line);
  transition: background .15s ease;
}
.mc-err-group__head:hover { background: var(--term-line); }
.mc-err-group__head.is-empty { opacity: .6; }
.mc-err-group__arrow {
  color: var(--term-dim); font-size: 14px; transition: transform .15s ease;
  display: inline-block; width: 14px; text-align: center;
}
.mc-err-group__arrow.is-collapsed { transform: rotate(-90deg); }
.mc-err-group__id {
  color: var(--term-fg); font-weight: 700; font-size: 15px;
  font-family: 'JetBrains Mono', 'Cascadia Code', 'Consolas', monospace;
}
.mc-err-group__count {
  color: var(--term-red); font-size: 13px; margin-left: auto;
  background: rgba(220, 38, 38, .12); padding: 2px 8px; border-radius: 10px;
  font-weight: 600;
}
.mc-err-group__body { padding: 4px 8px; }
.mc-err-line {
  display: flex; gap: 12px; padding: 5px 8px;
  border-bottom: 1px dashed var(--term-line);
  font-size: 15px; line-height: 1.6; word-break: break-all;
}
.mc-err-line:last-child { border-bottom: none; }
.mc-err-line__idx {
  color: var(--term-dim); flex-shrink: 0; font-size: 13px;
  font-family: 'JetBrains Mono', 'Cascadia Code', 'Consolas', monospace;
  min-width: 36px;
}
.mc-err-line__msg { color: var(--term-fg); flex: 1; white-space: pre-wrap; }
</style>
