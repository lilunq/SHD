<script setup>
import { computed, ref } from 'vue'
import {
  Activity, AlertTriangle, ArrowDownRight, ArrowUpRight, Bell, BookOpen,
  Building2, Check, CheckCircle2, ChevronDown, ChevronRight, CircleAlert,
  Cpu, Database, Fan, Gauge, Layers3, Leaf, Lightbulb, MapPin, Network,
  Scan, ShieldCheck, Snowflake, Sparkles, Thermometer, Users, Wind, Zap
} from 'lucide-vue-next'

const score = 98.6
const activeFloor = ref('出站层')
const activeTask = ref(0)
const selectedMode = ref('全站')
const analysisItems = ref([
  { type:'能耗分析', title:'高架层区域能耗异常上升', desc:'建议：检查空调策略与设备状态', level:'高风险', action:'一键执行', color:'danger', floor:'高架层' },
  { type:'客流分析', title:'1F商业区人流密度上升', desc:'建议：提升新风量，关注空气质量', level:'中风险', action:'确认', color:'warning', floor:'出站层' },
  { type:'设备运维', title:'B2设备振动异常', desc:'建议：检查轴承运行状态', level:'优化建议', action:'查看', color:'info', floor:'站台层' }
])
const agents = [
  { name:'系统Agent', task:12, state:'分析中', cls:'system', icon:Network },
  { name:'能管Agent', task:8, state:'已完成', cls:'energy', icon:Zap },
  { name:'运维Agent', task:10, state:'分析中', cls:'ops', icon:Activity },
  { name:'冷热源Agent', task:7, state:'已完成', cls:'hvac', icon:Snowflake }
]
const floors = [
  { name:'出站层', metric:'区域评分', value:'92.5', unit:'↑', cls:'good', x:2, y:13 },
  { name:'侧式站房', metric:'待处理', value:'7', unit:'项', cls:'cyan', x:2, y:52 },
  { name:'高架层', metric:'告警', value:'3', unit:'个', cls:'danger', x:71, y:15, risk:'风险等级 高' },
  { name:'高架夹层', metric:'能耗异常', value:'2', unit:'区域', cls:'warning', x:77, y:57 },
  { name:'站台层', metric:'设备健康度', value:'98.7%', unit:'', cls:'good', x:2, y:80 },
  { name:'地下设备层', metric:'设备状态', value:'正常', unit:'', cls:'cyan', x:69, y:83 }
]
const current = computed(() => analysisItems.value[activeTask.value])
const aiSummary = computed(() => ({
  title: current.value.title,
  desc: current.value.desc,
  type: current.value.type,
  level: current.value.level
}))
function focusFloor(name) { activeFloor.value = name }
function selectTask(index) {
  activeTask.value = index
  activeFloor.value = analysisItems.value[index].floor
}
function actOnItem(item) {
  if (item.action === '一键执行') item.action = '执行中'
  else if (item.action === '确认') item.action = '已确认'
  else item.action = '已查看'
}
</script>

<template>
  <main class="screen-shell">
    <header class="screen-header">
      <div class="header-line"></div>
      <div class="header-title">上海东站 · 智慧底座</div>
    </header>

    <div class="dashboard-grid">
      <aside class="left-panel glass-panel">
        <section class="left-section overview-section">
          <div class="section-title"><span class="title-icon pulse"><Activity :size="18"/></span><b>全站运行态势</b><span class="title-status">AI 评估 · 正常</span></div>
          <div class="health-main">
            <div class="health-meter">
              <svg viewBox="0 0 150 126" aria-label="健康评分98.6分">
                <path class="meter-bg" d="M 17 108 A 58 58 0 0 1 133 108"/>
                <path class="meter-fg" d="M 17 108 A 58 58 0 0 1 133 108"/>
              </svg>
              <div class="meter-value"><strong>98.6</strong><small>分</small></div>
            </div>
            <div class="health-copy"><strong>运行良好</strong><span>各项指标正常</span><span>暂无重大风险</span></div>
          </div>
          <div class="health-chart">
            <svg viewBox="0 0 320 74" preserveAspectRatio="none">
              <defs><linearGradient id="healthFill" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#11d8ed" stop-opacity=".42"/><stop offset="1" stop-color="#11d8ed" stop-opacity="0"/></linearGradient></defs>
              <path class="health-area" d="M2 49 L22 46 L42 51 L62 44 L82 39 L102 43 L122 39 L142 31 L162 35 L182 28 L202 22 L222 27 L242 18 L262 14 L282 8 L302 12 L318 7 L318 74 L2 74Z"/>
              <path class="health-line" d="M2 49 L22 46 L42 51 L62 44 L82 39 L102 43 L122 39 L142 31 L162 35 L182 28 L202 22 L222 27 L242 18 L262 14 L282 8 L302 12 L318 7"/>
              <g class="health-dots"><circle cx="2" cy="49" r="2.5"/><circle cx="42" cy="51" r="2.5"/><circle cx="82" cy="39" r="2.5"/><circle cx="122" cy="39" r="2.5"/><circle cx="162" cy="35" r="2.5"/><circle cx="202" cy="22" r="2.5"/><circle cx="242" cy="18" r="2.5"/><circle cx="282" cy="8" r="2.5"/><circle cx="318" cy="7" r="2.5"/></g>
            </svg>
            <div class="chart-time"><span>00:00</span><span>06:00</span><span>12:00</span><span>18:00</span><span>24:00</span></div>
          </div>
        </section>

        <section class="left-section energy-section">
          <div class="section-title"><span class="title-icon yellow"><Zap :size="18"/></span><b>能耗概况</b><span class="section-chip green"><ArrowDownRight :size="14"/> 8.6% 较昨日</span></div>
          <div class="energy-main"><div class="energy-number"><strong>286.7</strong><span>MWh</span></div><div class="energy-copy"><b>今日能耗</b><span>较昨日 -6.2%</span></div></div>
          <div class="energy-bars"><i v-for="(h,i) in [5,8,7,12,17,24,21,30,38,47,59,72]" :key="i" :style="{height:h+'%'}"></i></div>
        </section>

        <section class="left-section device-section">
          <div class="section-title"><span class="title-icon blue"><Activity :size="18"/></span><b>设备运维</b><span class="section-chip amber"><AlertTriangle :size="13"/> 风险等级：中</span></div>
          <div class="device-kpis">
            <div><strong>12,680</strong><span>设备总数</span></div>
            <div><strong class="warning-text">84</strong><span>异常设备</span></div>
            <div><strong>12</strong><span>待处理工单</span></div>
          </div>
          <div class="risk-level"><span>风险分布</span><div><i class="risk-low"></i><i class="risk-mid"></i><i class="risk-high"></i></div><b>低 62　中 28　高 4</b></div>
        </section>

        <section class="left-section environment-section">
          <div class="section-title"><span class="title-icon leaf"><Leaf :size="18"/></span><b>环境</b><span class="section-chip green">空气质量：优</span></div>
          <div class="environment-content">
            <div class="radar-wrap">
              <svg viewBox="0 0 190 174" class="radar-chart">
                <g class="radar-grid"><polygon points="95,16 164,66 138,147 52,147 26,66"/><polygon points="95,36 147,74 127,132 63,132 43,74"/><polygon points="95,57 130,82 117,117 73,117 60,82"/><path d="M95 16V147 M26 66L138 147 M164 66L52 147 M26 66L138 147 M164 66L52 147"/></g>
                <polygon class="radar-data" points="95,25 147,79 124,126 65,136 48,75"/>
                <g class="radar-points"><circle cx="95" cy="25" r="3"/><circle cx="147" cy="79" r="3"/><circle cx="124" cy="126" r="3"/><circle cx="65" cy="136" r="3"/><circle cx="48" cy="75" r="3"/></g>
                <g class="radar-labels"><text x="95" y="10" text-anchor="middle">温度</text><text x="169" y="70">湿度</text><text x="137" y="163">PM2.5</text><text x="50" y="163">噪声</text><text x="5" y="70">风速</text></g>
              </svg>
            </div>
            <div class="env-values"><div><strong>22.5°C</strong><span>温度</span></div><div><strong>54%</strong><span>湿度</span></div><div><strong>12 μg/m³</strong><span>PM2.5</span></div></div>
          </div>
        </section>
      </aside>

      <section class="center-stage">
        <div class="station-visual">
          <img class="station-image" src="/assets/shd-station-twin.webp" alt="上海东站数字孪生分层站房模型"/>
          <div class="station-vignette"></div>
          <div class="spatial-grid"></div>
          <div class="scan-beam"></div>
          <div class="floor-cards">
            <button v-for="floor in floors" :key="floor.name" class="floor-card" :class="[floor.cls,{active:activeFloor===floor.name}]" :style="{left:floor.x+'%',top:floor.y+'%'}" @click="focusFloor(floor.name)">
              <span class="floor-thumb"><Building2 :size="19"/></span>
              <span class="floor-card-copy"><b>{{ floor.name }}</b><small>{{ floor.metric }} <strong>{{ floor.value }}</strong><em>{{ floor.unit }}</em></small><small v-if="floor.risk" class="floor-risk">{{ floor.risk }}</small></span>
              <span v-if="floor.cls==='danger'" class="floor-alert">!</span>
            </button>
          </div>
          <div class="active-floor-chip"><span class="live-dot"></span> 当前聚焦：{{ activeFloor }}</div>
        </div>

        <section class="current-analysis">
          <div class="analysis-orb"><div class="orb-halo"></div><div class="orb-core">AI</div></div>
          <div class="analysis-content">
            <div class="analysis-heading"><span class="live-dot"></span><b>AI 正在分析 ...</b><small>实时分析任务 · {{ activeFloor }}</small></div>
            <div class="analysis-body">
              <div class="analysis-description"><span>问题描述：</span><b>{{ aiSummary.title }}</b><small>{{ aiSummary.desc }}</small></div>
              <div class="analysis-meta"><div><span>分类：</span><b>{{ aiSummary.type }}</b></div><div><span>告警等级：</span><b :class="current.color">{{ aiSummary.level }}</b></div></div>
            </div>
          </div>
        </section>
      </section>

      <aside class="right-panel">
        <section class="glass-panel base-panel">
          <div class="section-title"><span class="title-icon base"><Network :size="18"/></span><b>智慧底座</b><span class="online-pill"><i></i> ONLINE</span></div>
          <div class="base-network">
            <div class="network-rings"></div>
            <div class="network-core"><span>AI</span></div>
            <div v-for="agent in agents" :key="agent.name" class="agent-node" :class="agent.cls">
              <component :is="agent.icon" :size="18"/><div><b>{{ agent.name }}</b><small>任务数 {{ agent.task }}</small><em>{{ agent.state }}</em></div>
            </div>
            <div class="support-node kb"><Database :size="20"/><div><b>知识库</b><small>知识库</small></div></div>
            <div class="support-node ontology"><Cpu :size="20"/><div><b>本体模型</b><small>实体关系</small></div></div>
          </div>
        </section>

        <section class="glass-panel stats-panel">
          <div class="section-title"><span class="title-icon blue"><Sparkles :size="18"/></span><b>AI 智能分析统计</b><span class="time-select">近5分钟 <ChevronDown :size="12"/></span></div>
          <div class="ai-stats">
            <div class="stat-new"><span>▥ 新发现</span><strong>12 <i>↑</i></strong></div>
            <div class="stat-risk"><span>▥ 风险预警</span><strong>7 <i>↑</i></strong></div>
            <div class="stat-opt"><span>▥ 优化建议</span><strong>8 <i>↑</i></strong></div>
            <div class="stat-hint"><span>▥ 提示</span><strong>5 <i>↑</i></strong></div>
          </div>
        </section>

        <section class="glass-panel insight-panel">
          <div class="section-title"><span class="title-icon ai">AI</span><b>智能分析列表</b><button class="view-more">查看更多 <ChevronRight :size="12"/></button></div>
          <div class="insight-list">
            <article v-for="(item,index) in analysisItems" :key="item.title" class="insight-item" :class="{selected:activeTask===index}" @click="selectTask(index)">
              <span class="insight-symbol" :class="item.color"><AlertTriangle v-if="item.color==='danger'||item.color==='warning'" :size="20"/><CircleAlert v-else :size="20"/></span>
              <div class="insight-copy"><b>{{ item.title }}</b><small>{{ item.desc }}</small></div>
              <span class="risk-tag" :class="item.color">{{ item.level }}</span>
              <button class="insight-action" @click.stop="actOnItem(item)">{{ item.action }}</button>
            </article>
          </div>
        </section>
      </aside>
    </div>
  </main>
</template>