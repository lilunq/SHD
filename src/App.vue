<script setup>
import { computed, ref } from 'vue'
import {
  Activity, AlertTriangle, ArrowDownRight, ArrowUpRight, AudioLines, Bell,
  Bot, Building2, Check, CheckCircle2, ChevronDown, ChevronLeft, ChevronRight,
  CircleHelp, Cpu, Eye, Fan, Flame, Gauge, Layers3, Lightbulb, MapPin,
  Maximize2, MessageCircle, Mic, Minus, MoreHorizontal, Navigation, Network,
  PanelRightClose, Pause, Play, Plus, Radio, Scan, Search, Send, Settings2,
  ShieldCheck, Snowflake, Sparkles, Thermometer, Waves, Wind, Zap, X, Users, BookOpen
} from 'lucide-vue-next'

const floors = [
  { id: '3F', name: '高架候车层', short: '3F', devices: 286, alarm: 2, crowd: '偏高' },
  { id: '2F', name: '候车大厅层', short: '2F', devices: 642, alarm: 4, crowd: '高' },
  { id: '1F', name: '站台 / 到达层', short: '1F', devices: 518, alarm: 1, crowd: '正常' },
  { id: 'B1', name: '地下设备层', short: 'B1', devices: 264, alarm: 1, crowd: '低' },
]
const activeFloor = ref('2F')
const viewMode = ref('overview')
const activeLayer = ref('综合态势')
const selectedDevice = ref('AHU-2F-018')
const showAssistant = ref(true)
const assistantExpanded = ref(false)
const showAgentFlow = ref(true)
const scanning = ref(true)
const exploded = ref(true)
const showLabels = ref(true)
const selectedTab = ref('全站')
const chatInput = ref('')
const chatMessages = ref([
  { role: 'assistant', text: '上海东站当前运行总体平稳。我正在持续融合 BAS 实时点位、客流与环境数据，发现 2F 候车大厅西侧存在一处环境偏差，已联动能管 Agent 与运维 Agent 进行交叉分析。' }
])
const currentTime = '2026-12-04 14:58:27'
const currentFloor = computed(() => floors.find(f => f.id === activeFloor.value))
const floorDevices = computed(() => devices.filter(d => d.floor === activeFloor.value))
const selected = computed(() => devices.find(d => d.id === selectedDevice.value) || devices[1])
const layerOptions = ['综合态势', '环境热力', '客流密度', '能耗分布', '设备告警']
const devices = [
  { id:'AHU-2F-018', name:'组合式空调机组', type:'空调末端', floor:'2F', area:'候车大厅西侧', status:'warning', value:'出风温度 18.6℃', icon:'wind', x:54, y:43 },
  { id:'CAM-2F-032', name:'客流分析摄像机', type:'视频监控', floor:'2F', area:'候车大厅中区', status:'normal', value:'在线 · 识别正常', icon:'eye', x:39, y:53 },
  { id:'LGT-2F-106', name:'智能照明回路', type:'照明系统', floor:'2F', area:'候车大厅东侧', status:'normal', value:'功率 12.8kW', icon:'light', x:72, y:57 },
  { id:'FAN-B1-011', name:'排烟风机 01', type:'通风设备', floor:'B1', area:'地下设备区', status:'alarm', value:'振动异常', icon:'fan', x:62, y:55 },
  { id:'CHP-1F-003', name:'冷冻水循环泵', type:'冷热源设备', floor:'1F', area:'设备机房', status:'normal', value:'运行频率 42Hz', icon:'snow', x:46, y:51 },
  { id:'ESC-1F-008', name:'自动扶梯 08', type:'垂直交通', floor:'1F', area:'站台连接区', status:'normal', value:'运行正常', icon:'activity', x:70, y:48 },
  { id:'SEN-3F-021', name:'温湿度传感器', type:'环境监测', floor:'3F', area:'候车夹层', status:'warning', value:'温度 27.4℃', icon:'thermo', x:58, y:40 },
]
const agents = [
  { name:'系统 Agent', sub:'任务编排与协同', state:'运行中', color:'violet', icon:Network },
  { name:'能管 Agent', sub:'客流 · 环境 · 能耗', state:'分析中', color:'cyan', icon:Zap },
  { name:'运维 Agent', sub:'设备健康与诊断', state:'已响应', color:'blue', icon:Activity },
  { name:'冷热源 Agent', sub:'负荷预测与群控', state:'待命', color:'ice', icon:Snowflake },
]
const layerDescription = computed(() => ({
  '综合态势':'融合设备状态、环境、客流与能源数据',
  '环境热力':'温度、湿度、CO₂、PM₂.₅ 等环境指标',
  '客流密度':'区域人数、密度分布与通行方向',
  '能耗分布':'分区负荷、设备能耗与能效表现',
  '设备告警':'异常设备、告警等级与空间位置'
}[activeLayer.value]))
function selectFloor(id) {
  activeFloor.value = id
  viewMode.value = 'floor'
  const first = devices.find(d => d.floor === id)
  if (first) selectedDevice.value = first.id
}
function selectLayer(layer) { activeLayer.value = layer }
function backToOverview() { viewMode.value = 'overview' }
function sendMessage() {
  const value = chatInput.value.trim()
  if (!value) return
  chatMessages.value.push({ role:'user', text:value })
  chatInput.value = ''
  setTimeout(() => {
    chatMessages.value.push({ role:'assistant', text:`已收到。我将以“${activeFloor.value} ${currentFloor.value.name}”为当前空间上下文，联合 BAS 点位、本体关系和相关 Agent 进行分析。当前为演示环境，分析结果使用模拟数据展示。` })
  }, 350)
}
function locateDevice(device) {
  selectedDevice.value = device.id
  activeFloor.value = device.floor
}
function runScan() {
  scanning.value = !scanning.value
}
</script>

<template>
  <div class="app-shell">
    <header class="topbar">
      <div class="brand-lockup">
        <div class="brand-mark"><Building2 :size="19" /></div>
        <div>
          <div class="brand-name">上海东站 <span>SMART BASE</span></div>
          <div class="brand-sub">BAS · AI DIGITAL TWIN PLATFORM</div>
        </div>
      </div>
      <nav class="main-nav">
        <button class="nav-item active"><Layers3 :size="15"/> 智慧底座</button>
        <button class="nav-item"><Building2 :size="15"/> 空间孪生</button>
        <button class="nav-item"><Network :size="15"/> Agent 协同</button>
        <button class="nav-item"><Activity :size="15"/> 运行态势</button>
      </nav>
      <div class="top-actions">
        <div class="live-indicator"><i></i> BAS 实时连接</div>
        <button class="icon-button" title="告警"><Bell :size="17"/><b class="notify-dot"></b></button>
        <button class="icon-button"><Settings2 :size="17"/></button>
        <div class="time-block"><strong>{{ currentTime.slice(11) }}</strong><small>2026.12.04 · 星期五</small></div>
      </div>
    </header>

    <main v-if="viewMode==='overview'" class="dashboard">
      <section class="hero-grid">
        <aside class="left-rail">
          <div class="panel status-panel">
            <div class="panel-heading"><span><ShieldCheck :size="16"/> 全站运行态势</span><button class="more-btn"><MoreHorizontal :size="17"/></button></div>
            <div class="health-overview">
              <div class="health-ring"><div><strong>98.6</strong><small>综合健康指数</small></div></div>
              <div class="health-copy"><span class="status-pill good"><i></i> 运行平稳</span><strong>全域运行状态良好</strong><small>AI 持续感知中 · 14:58 更新</small></div>
            </div>
            <div class="metric-grid">
              <div class="metric"><span>实时接入点位</span><strong>15,828<small> 个</small></strong><em class="up">在线 99.8%</em></div>
              <div class="metric"><span>设备运行</span><strong>2,864<small> 台</small></strong><em>异常 07 台</em></div>
              <div class="metric"><span>今日客流</span><strong>13,841<small> 人</small></strong><em class="up">实时流量 492 人</em></div>
              <div class="metric"><span>今日综合能耗</span><strong>117.24<small> MWh</small></strong><em class="up">较基线 ↓ 6.2%</em></div>
            </div>
            <div class="panel-divider"></div>
            <div class="mini-section-title">AI 全域洞察 <span class="ai-tag"><Sparkles :size="11"/> LIVE</span></div>
            <div class="insight-row"><span class="insight-icon purple"><Sparkles :size="14"/></span><div><strong>识别 3 项值得关注的变化</strong><small>2 项环境偏差 · 1 项设备异常</small></div><ChevronRight :size="15"/></div>
            <div class="insight-row"><span class="insight-icon cyan"><Waves :size="14"/></span><div><strong>客流与环境双因子分析完成</strong><small>候车大厅局部负荷存在优化空间</small></div><ChevronRight :size="15"/></div>
          </div>

          <div class="panel floor-panel">
            <div class="panel-heading"><span><Layers3 :size="16"/> 楼层空间导航</span><span class="tiny-muted">4 个空间层级</span></div>
            <div class="floor-list">
              <button v-for="floor in floors" :key="floor.id" class="floor-item" :class="{selected:activeFloor===floor.id}" @click="selectFloor(floor.id)">
                <span class="floor-code">{{ floor.short }}</span>
                <span class="floor-meta"><strong>{{ floor.name }}</strong><small>{{ floor.devices }} 台设备 · {{ floor.crowd }}客流</small></span>
                <span v-if="floor.alarm" class="floor-alarm">{{ floor.alarm }}<small>告警</small></span>
                <Check v-else :size="15" class="floor-check"/>
              </button>
            </div>
            <div class="floor-footer"><span><i class="legend-dot cyan-dot"></i> 当前选中楼层</span><span>点击楼层进入空间</span></div>
          </div>

          <div class="panel quick-panel">
            <div class="panel-heading"><span><Radio :size="16"/> 数据图层</span><span class="tiny-muted">点击切换</span></div>
            <div class="layer-grid">
              <button v-for="(layer,i) in layerOptions" :key="layer" class="layer-chip" :class="{chosen:activeLayer===layer}" @click="selectLayer(layer)">
                <span class="layer-symbol" :class="'symbol-'+i"><component :is="[Activity, Thermometer, Users, Zap, AlertTriangle][i] || Activity" :size="14"/></span>{{ layer }}
              </button>
            </div>
          </div>
        </aside>

        <section class="center-stage">
          <div class="stage-head">
            <div><div class="eyebrow"><span class="eyebrow-line"></span> DIGITAL TWIN / SPATIAL COMMAND</div><h1>上海东站 <span>数字孪生空间</span></h1></div>
            <div class="stage-head-actions">
              <span class="layer-current"><i></i>{{ activeLayer }}</span>
              <button class="square-tool" @click="showLabels=!showLabels" :class="{on:showLabels}" title="设备标签"><MapPin :size="15"/></button>
              <button class="square-tool" @click="exploded=!exploded" :class="{on:exploded}" title="楼层剖切"><Layers3 :size="15"/></button>
              <button class="square-tool" @click="runScan" :class="{on:scanning}" title="AI 扫描"><Scan :size="15"/></button>
              <button class="square-tool"><Maximize2 :size="15"/></button>
            </div>
          </div>

          <div class="stage-canvas" :class="['layer-'+layerOptions.indexOf(activeLayer),{scanning}]">
            <div class="canvas-grid"></div>
            <div class="canvas-glow"></div>
            <div class="axis-label axis-x">X / 站房东西向</div><div class="axis-label axis-y">Y / 站房南北向</div>
            <div class="space-caption"><span class="pulse-dot"></span> LIVE SPATIAL DATA <small>空间数据已同步</small></div>
            <div class="floor-stack" :class="{exploded}">
              <div class="floor-slab slab-3f" :class="{active:activeFloor==='3F'}" @click="selectFloor('3F')">
                <div class="slab-top"><div class="roof-ridge"></div><div class="roof-wing"></div><div class="roof-window"></div><span class="slab-name">3F · 高架候车层</span></div>
                <span class="slab-edge"></span>
              </div>
              <div class="floor-slab slab-2f" :class="{active:activeFloor==='2F'}" @click="selectFloor('2F')">
                <div class="slab-top"><div class="hall-core"></div><div class="hall-wing left"></div><div class="hall-wing right"></div><div class="hall-glass"></div><span class="slab-name">2F · 候车大厅层</span></div><span class="slab-edge"></span>
              </div>
              <div class="floor-slab slab-1f" :class="{active:activeFloor==='1F'}" @click="selectFloor('1F')">
                <div class="slab-top"><div class="platform-roof"></div><div class="platform-line"></div><span class="slab-name">1F · 站台 / 到达层</span></div><span class="slab-edge"></span>
              </div>
              <div class="floor-slab slab-b1" :class="{active:activeFloor==='B1'}" @click="selectFloor('B1')">
                <div class="slab-top"><div class="basement-block"></div><div class="basement-pipes"></div><span class="slab-name">B1 · 地下设备层</span></div><span class="slab-edge"></span>
              </div>
            </div>

            <div v-if="activeLayer!=='综合态势'" class="heatmap-overlay">
              <div class="heat-blob heat-a"></div><div class="heat-blob heat-b"></div><div class="heat-blob heat-c"></div>
              <div class="heat-legend"><strong>{{ activeLayer }}</strong><span><i class="heat-cool"></i>低 <i class="heat-mid"></i>中 <i class="heat-hot"></i>高</span></div>
            </div>
            <button v-for="device in floorDevices" v-show="showLabels" :key="device.id" class="device-pin" :class="[device.status,{focused:selectedDevice===device.id}]" :style="{left:device.x+'%',top:device.y+'%'}" @click.stop="locateDevice(device)">
              <span class="pin-pulse"></span><span class="pin-core"></span><span class="pin-label">{{ device.name }}</span>
            </button>
            <div class="scan-plane" v-if="scanning"><div class="scan-line"></div><span>AI SPATIAL SCANNING</span></div>
            <div class="stage-controls">
              <button @click="exploded=!exploded"><Layers3 :size="14"/> {{ exploded?'收拢楼层':'分层剖切' }}</button>
              <button @click="showLabels=!showLabels"><Eye :size="14"/> {{ showLabels?'隐藏标注':'显示设备' }}</button>
            </div>
            <div class="stage-floor-control">
              <button v-for="floor in floors" :key="floor.id" :class="{active:activeFloor===floor.id}" @click="selectFloor(floor.id)">{{ floor.id }}</button>
            </div>
            <div class="north-indicator">N <Navigation :size="16"/></div>
            <div class="stage-bottom-caption"><span>{{ currentFloor.name }}</span><i></i>{{ layerDescription }}</div>
          </div>

          <div class="stage-stats">
            <div class="stage-stat"><span class="stat-icon"><Building2 :size="15"/></span><div><small>当前空间设备</small><strong>{{ currentFloor.devices }} <em>台</em></strong></div></div>
            <div class="stage-stat"><span class="stat-icon"><Thermometer :size="15"/></span><div><small>环境综合状态</small><strong>24.6 <em>℃ · 舒适</em></strong></div></div>
            <div class="stage-stat"><span class="stat-icon"><Users :size="15"/></span><div><small>实时客流密度</small><strong>0.68 <em>人/㎡</em></strong></div></div>
            <div class="stage-stat"><span class="stat-icon"><Zap :size="15"/></span><div><small>当前空间能耗</small><strong>286.7 <em>kWh</em></strong></div></div>
            <div class="stage-stat ai-stat"><span class="stat-icon"><Sparkles :size="15"/></span><div><small>AI 空间洞察</small><strong>2 <em>项待关注</em></strong></div></div>
          </div>
        </section>

        <aside class="right-rail">
          <div class="panel agent-panel">
            <div class="panel-heading"><span><Network :size="16"/> Agent 智能协同</span><span class="live-label"><i></i> 4 AGENTS ONLINE</span></div>
            <div class="agent-orbit">
              <div class="orbit-ring ring-one"></div><div class="orbit-ring ring-two"></div>
              <div class="orbit-core"><Sparkles :size="22"/><strong>智慧底座</strong><small>BASE AGENT</small></div>
              <div class="orbit-node node-system"><Network :size="15"/><small>系统</small></div>
              <div class="orbit-node node-energy"><Zap :size="15"/><small>能管</small></div>
              <div class="orbit-node node-ops"><Activity :size="15"/><small>运维</small></div>
              <div class="orbit-node node-hvac"><Snowflake :size="15"/><small>冷热源</small></div>
              <div class="orbit-flow flow-one"></div><div class="orbit-flow flow-two"></div>
            </div>
            <div class="agent-status-list">
              <div v-for="agent in agents" :key="agent.name" class="agent-status">
                <span class="agent-mini" :class="agent.color"><component :is="agent.icon" :size="13"/></span>
                <div><strong>{{ agent.name }}</strong><small>{{ agent.sub }}</small></div>
                <span class="agent-state" :class="agent.color">{{ agent.state }}</span>
              </div>
            </div>
          </div>

          <div class="panel collab-panel">
            <div class="panel-heading"><span><Sparkles :size="16"/> AI 正在处理</span><button class="collapse-btn" @click="showAgentFlow=!showAgentFlow"><ChevronDown :size="15" :class="{rotated:!showAgentFlow}"/></button></div>
            <div v-if="showAgentFlow" class="task-card">
              <div class="task-top"><span class="task-running"><i></i> 多 Agent 联合分析</span><small>任务 #AI-0286</small></div>
              <strong>候车大厅环境与能耗协同分析</strong>
              <div class="task-progress"><span></span></div>
              <div class="task-steps">
                <div class="task-step done"><CheckCircle2 :size="13"/><span>系统 Agent 创建分析任务</span><small>完成</small></div>
                <div class="task-step done"><CheckCircle2 :size="13"/><span>能管 Agent 分析双因子</span><small>完成</small></div>
                <div class="task-step active"><span class="step-spinner"></span><span>运维 Agent 核验关联设备</span><small>分析中</small></div>
                <div class="task-step"><span class="step-wait"></span><span>冷热源 Agent 评估负荷策略</span><small>等待</small></div>
              </div>
              <button class="task-detail">查看协作过程 <ChevronRight :size="13"/></button>
            </div>
          </div>

          <div class="panel selected-panel">
            <div class="panel-heading"><span><MapPin :size="16"/> 空间对象</span><span class="tiny-muted">已选中</span></div>
            <div class="selected-device">
              <div class="device-avatar"><Wind v-if="selected.icon==='wind'"/><Eye v-else-if="selected.icon==='eye'"/><Lightbulb v-else-if="selected.icon==='light'"/><Fan v-else-if="selected.icon==='fan'"/><Snowflake v-else-if="selected.icon==='snow'"/><Activity v-else/></div>
              <div class="selected-info"><strong>{{ selected.name }}</strong><small>{{ selected.id }} · {{ selected.area }}</small></div>
              <span class="device-status" :class="selected.status">{{ selected.status==='normal'?'正常':selected.status==='warning'?'关注':'故障' }}</span>
            </div>
            <div class="device-value"><span>实时状态</span><strong>{{ selected.value }}</strong></div>
            <div class="device-actions"><button><Eye :size="13"/> 查看详情</button><button @click="showAssistant=true"><Sparkles :size="13"/> AI 分析</button></div>
          </div>
        </aside>
      </section>

      <section class="bottom-grid">
        <div class="panel bottom-panel bas-panel">
          <div class="panel-heading"><span><Cpu :size="16"/> BAS 实时感知</span><span class="tiny-muted">DATA STREAM / 1.2s</span></div>
          <div class="bas-metrics">
            <div><small>数据接入</small><strong>15,828</strong><em>点位</em></div>
            <div><small>实时通讯</small><strong>99.8%</strong><em>在线率</em></div>
            <div><small>今日告警</small><strong class="warning-text">08</strong><em>条</em></div>
            <div><small>数据吞吐</small><strong>2,486</strong><em>条/s</em></div>
          </div>
          <div class="stream-line"><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span></div>
        </div>
        <div class="panel bottom-panel insight-panel">
          <div class="panel-heading"><span><Sparkles :size="16"/> AI 主动洞察</span><span class="ai-tag"><i></i> 持续感知</span></div>
          <div class="bottom-insight"><span class="insight-priority">关注</span><div><strong>2F 候车大厅西侧环境指标偏离舒适区间</strong><small>温度变化与局部客流上升存在关联，已触发能管 / 运维联合分析。</small></div><button @click="showAssistant=true">查看 <ChevronRight :size="13"/></button></div>
          <div class="bottom-insight"><span class="insight-priority normal">建议</span><div><strong>预计 16:00 车站冷负荷将出现阶段性上升</strong><small>冷热源 Agent 正在评估设备组合与负荷响应策略。</small></div><button @click="showAssistant=true">查看 <ChevronRight :size="13"/></button></div>
        </div>
        <div class="panel bottom-panel knowledge-panel">
          <div class="panel-heading"><span><Network :size="16"/> 智慧底座能力</span><span class="tiny-muted">CORE SERVICES</span></div>
          <div class="core-services">
            <div><span class="service-icon violet"><Bot :size="16"/></span><strong>大模型引擎</strong><small>推理与编排</small></div>
            <div><span class="service-icon cyan"><Network :size="16"/></span><strong>站房本体</strong><small>实体与关系</small></div>
            <div><span class="service-icon blue"><BookOpen :size="16"/></span><strong>知识库</strong><small>知识增强</small></div>
            <div><span class="service-icon green"><ShieldCheck :size="16"/></span><strong>安全策略</strong><small>权限与审计</small></div>
          </div>
        </div>
      </section>
    </main>

    <main v-else class="floor-detail">
      <div class="floor-detail-head">
        <div>
          <div class="eyebrow"><span class="eyebrow-line"></span> SPATIAL DETAIL / FLOOR INTELLIGENCE</div>
          <div class="floor-title-row"><button class="back-button" @click="backToOverview"><ChevronLeft :size="15"/> 全站总览</button><h1>{{ currentFloor.name }} <span>{{ activeFloor }} · 楼层空间驾驶舱</span></h1></div>
          <p>空间数据、设备状态与 AI 洞察已关联到当前楼层</p>
        </div>
        <div class="floor-switcher"><button v-for="floor in floors" :key="floor.id" :class="{active:activeFloor===floor.id}" @click="selectFloor(floor.id)">{{ floor.id }} <small>{{ floor.name }}</small></button></div>
      </div>
      <div class="floor-kpis">
        <div><span><Building2 :size="15"/> 接入设备</span><strong>{{ currentFloor.devices }} <small>台</small></strong><em>在线率 99.6%</em></div>
        <div><span><Thermometer :size="15"/> 环境温度</span><strong>24.6 <small>℃</small></strong><em class="good-text">舒适区间</em></div>
        <div><span><Users :size="15"/> 实时客流</span><strong>1,284 <small>人</small></strong><em>密度 0.68 人/㎡</em></div>
        <div><span><Zap :size="15"/> 当前能耗</span><strong>286.7 <small>kWh</small></strong><em class="good-text">较基线 ↓ 4.8%</em></div>
        <div><span><AlertTriangle :size="15"/> 告警事件</span><strong class="warning-text">{{ currentFloor.alarm }} <small>项</small></strong><em>1 项待确认</em></div>
      </div>
      <div class="floor-workspace">
        <section class="panel floor-map-panel">
          <div class="panel-heading"><span><MapPin :size="16"/> 楼层空间态势图</span><div class="map-panel-tools"><span class="layer-current"><i></i>{{ activeLayer }}</span><button class="square-tool" @click="runScan" :class="{on:scanning}"><Scan :size="14"/></button><button class="square-tool" @click="showLabels=!showLabels"><Eye :size="14"/></button></div></div>
          <div class="floor-map" :class="['map-layer-'+layerOptions.indexOf(activeLayer),{scanning}]">
            <div class="map-grid"></div><div class="map-outline"><div class="map-hall hall-main"><span>候车大厅 / 主公共空间</span></div><div class="map-hall hall-west"><span>西侧候车区</span></div><div class="map-hall hall-east"><span>东侧商业区</span></div><div class="map-hall hall-south"><span>南侧通道</span></div><div class="map-corridor"></div></div>
            <div v-if="activeLayer!=='综合态势'" class="map-heat"><i></i><i></i><i></i><i></i></div>
            <button v-for="device in floorDevices" v-show="showLabels" :key="device.id" class="map-device" :class="[device.status,{active:selectedDevice===device.id}]" :style="{left:device.x+'%',top:device.y+'%'}" @click="locateDevice(device)"><span></span><small>{{ device.name }}</small></button>
            <div class="map-scan" v-if="scanning"></div>
            <div class="map-legend"><span><i class="legend-normal"></i>正常</span><span><i class="legend-warning"></i>关注</span><span><i class="legend-alarm"></i>故障</span></div>
          </div>
          <div class="map-layer-switch"><button v-for="layer in layerOptions" :key="layer" :class="{active:activeLayer===layer}" @click="selectLayer(layer)">{{ layer }}</button></div>
        </section>
        <aside class="floor-side-column">
          <section class="panel floor-ai-panel">
            <div class="panel-heading"><span><Sparkles :size="16"/> AI 空间洞察</span><span class="ai-tag">LIVE ANALYSIS</span></div>
            <div class="floor-ai-summary"><span class="ai-orb"><Sparkles :size="19"/></span><div><strong>当前楼层运行总体平稳</strong><small>AI 已融合 BAS、环境、客流与能耗数据</small></div></div>
            <div class="floor-ai-alert"><span class="alert-mark"><AlertTriangle :size="14"/></span><div><strong>发现 2 项值得关注的变化</strong><small>西侧环境温度偏高；局部客流密度上升</small></div></div>
            <div class="floor-ai-alert purple-alert"><span class="alert-mark"><Network :size="14"/></span><div><strong>已触发多 Agent 联合分析</strong><small>能管 Agent 分析双因子，运维 Agent 核验关联设备</small></div></div>
            <button class="full-action" @click="showAssistant=true">向东智询问当前楼层 <Sparkles :size="13"/></button>
          </section>
          <section class="panel floor-device-panel">
            <div class="panel-heading"><span><Cpu :size="16"/> 设备状态列表</span><span class="tiny-muted">{{ floorDevices.length }} 个示例对象</span></div>
            <button v-for="device in floorDevices" :key="device.id" class="floor-device-row" :class="{selected:selectedDevice===device.id}" @click="locateDevice(device)">
              <span class="device-dot" :class="device.status"></span><span><strong>{{ device.name }}</strong><small>{{ device.id }} · {{ device.area }}</small></span><em :class="device.status">{{ device.status==='normal'?'正常':device.status==='warning'?'关注':'故障' }}</em>
            </button>
          </section>
          <section class="panel floor-collab-mini">
            <div class="panel-heading"><span><Network :size="15"/> Agent 协同状态</span><span class="live-label"><i></i> ACTIVE</span></div>
            <div class="mini-agent-flow"><span class="mini-agent-node violet-node">系统</span><i></i><span class="mini-agent-node cyan-node">能管</span><i></i><span class="mini-agent-node blue-node">运维</span><i></i><span class="mini-agent-node ice-node">冷热源</span></div>
            <small>候车大厅环境与能耗协同分析 · 进行中</small>
          </section>
        </aside>
      </div>
    </main>
    <button class="assistant-fab" :class="{expanded:assistantExpanded}" @click="showAssistant=!showAssistant">
      <span class="fab-orbit"><Sparkles :size="21"/></span><span class="fab-text"><strong>东智</strong><small>AI 智慧助手</small></span><i class="fab-live"></i>
    </button>

    <Transition name="assistant">
      <section v-if="showAssistant" class="assistant-window" :class="{wide:assistantExpanded}">
        <div class="assistant-head">
          <div class="assistant-avatar"><Sparkles :size="18"/></div>
          <div><strong>东智 · 智慧助手</strong><small><i></i> 已连接 BAS / 4 个 Agent</small></div>
          <div class="assistant-head-actions"><button @click="assistantExpanded=!assistantExpanded"><Maximize2 :size="14"/></button><button @click="showAssistant=false"><X :size="16"/></button></div>
        </div>
        <div class="assistant-context"><MapPin :size="12"/> 当前上下文：{{ activeFloor }} {{ currentFloor.name }} · {{ activeLayer }}</div>
        <div class="chat-body">
          <div v-for="(message,index) in chatMessages" :key="index" class="chat-message" :class="message.role">
            <div v-if="message.role==='assistant'" class="chat-avatar"><Sparkles :size="13"/></div>
            <p>{{ message.text }}</p>
          </div>
          <div class="assistant-suggestion"><span>你可以问我</span><button @click="chatInput='分析当前楼层环境与客流关系'">分析当前楼层</button><button @click="chatInput='定位当前楼层的异常设备'">定位异常设备</button></div>
        </div>
        <form class="chat-input" @submit.prevent="sendMessage">
          <input v-model="chatInput" placeholder="询问车站运行情况，或指挥 Agent..." />
          <button type="button" class="voice-button"><Mic :size="16"/></button>
          <button type="submit" class="send-button"><Send :size="15"/></button>
        </form>
      </section>
    </Transition>
    <footer class="footer-bar"><span><i></i> BAS 数据链路正常</span><span>智慧底座 v0.1.0 · 模拟数据演示</span><span>数据刷新 1.2s <AudioLines :size="12"/></span></footer>
  </div>
</template>

