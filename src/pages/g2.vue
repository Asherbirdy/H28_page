<script setup lang='ts'>
import { useHead } from '@vueuse/head'
import {
  NBackTop,
  NConfigProvider,
  NEmpty,
  NFloatButton,
  NModal,
  NSelect,
  NSpin,
  NTabPane,
  NTabs
} from 'naive-ui'
import type { GlobalThemeOverrides } from 'naive-ui'

import { fetchGanhuParticipants } from '@/hook/apis/ganhu'
import type { GanhuParticipant } from '@/types/apis/ganhu'

// 設定頁面標題
useHead({
  title: '12/06港湖集中'
})

// 溫馨暖色系 Naive UI 局部主題設定（不影響其他頁面）
const warmThemeOverrides: GlobalThemeOverrides = {
  common: {
    primaryColor: '#C26A3D',
    primaryColorHover: '#D47B4D',
    primaryColorPressed: '#A7552B',
    primaryColorSuppl: '#D47B4D',
    borderRadius: '14px',
    fontFamily: '\'Noto Sans TC\', \'PingFang TC\', \'Microsoft JhengHei\', sans-serif',
    textColorBase: '#3E2F26',
    textColor1: '#3E2F26',
    textColor2: '#5C493E',
    textColor3: '#8C786B'
  },
  Tabs: {
    colorSegment: '#F3E8DB',
    tabColorSegment: '#FFFDF9',
    tabTextColorSegment: '#7A6456',
    tabTextColorActiveSegment: '#B55A2E',
    tabTextColorHoverSegment: '#B55A2E',
    tabFontWeightActive: '600',
    tabBorderRadius: '14px',
    tabPaddingLargeSegment: '10px 12px'
  },
  Select: {
    peers: {
      InternalSelection: {
        borderRadius: '14px',
        color: '#FFFDF9',
        border: '1px solid #E8D9C8',
        borderHover: '1px solid #D48C63',
        borderFocus: '1px solid #C26A3D',
        boxShadowFocus: '0 0 0 3px rgba(194, 106, 61, 0.14)',
        placeholderColor: '#A08B7D'
      },
      InternalSelectMenu: {
        borderRadius: '14px',
        color: '#FFFDF9',
        optionTextColorActive: '#B55A2E',
        optionColorActive: '#FDF2E6',
        optionColorPending: '#FAF1E7'
      }
    }
  },
  Card: {
    borderRadius: '22px',
    colorModal: '#FFFBF5',
    titleTextColor: '#3E2F26'
  },
  FloatButton: {
    colorPrimary: '#C26A3D',
    colorPrimaryHover: '#D47B4D',
    colorPrimaryPressed: '#A7552B',
    boxShadow: '0 10px 26px rgba(181, 90, 46, 0.32)',
    boxShadowHover: '0 12px 30px rgba(181, 90, 46, 0.42)'
  },
  BackTop: {
    color: '#FFFDF9',
    iconColor: '#B55A2E',
    iconColorHover: '#964721',
    boxShadow: '0 6px 18px rgba(122, 84, 52, 0.16)'
  }
}

interface BusGroup {
  busName: string
  participants: GanhuParticipant[]
}

const loading = ref(false)
const participants = ref<GanhuParticipant[]>([])
const errorMessage = ref('')

// Tab 狀態
const activeTab = ref('departure')

// 中文數字映射
const chineseNumMap: Record<string, number> = {
  '一': 1, '二': 2, '三': 3, '四': 4, '五': 5, '六': 6, '七': 7, '八': 8, '九': 9, '十': 10
}

// 提取車次/桌次數字（支援中文與阿拉伯數字）
const extractNumber = (str: string): number => {
  for (const [chinese, num] of Object.entries(chineseNumMap)) {
    if (str.includes(chinese)) {
      return num
    }
  }
  const match = str.match(/(\d+)/)
  return match ? parseInt(match[0]) : Number.MAX_SAFE_INTEGER
}

const busGroups = computed(() => {
  if (!Array.isArray(participants.value)) {
    console.error('participants 不是陣列:', participants.value)
    return []
  }

  const groups = new Map<string, GanhuParticipant[]>()

  participants.value.forEach(p => {
    if (p.busGo && p.busGo !== '無需搭車' && p.busGo !== '無') {
      if (!groups.has(p.busGo)) {
        groups.set(p.busGo, [])
      }
      groups.get(p.busGo)!.push(p)
    }
  })

  const result: BusGroup[] = Array.from(groups.entries())
    .map(([busName, participants]) => ({
      busName,
      participants
    }))
    .sort((a, b) => extractNumber(a.busName) - extractNumber(b.busName))

  return result
})

const busBlendGroups = computed(() => {
  if (!Array.isArray(participants.value)) {
    console.error('participants 不是陣列:', participants.value)
    return []
  }

  const groups = new Map<string, GanhuParticipant[]>()

  participants.value.forEach(p => {
    if (p.busBlend && p.busBlend !== '無需搭車' && p.busBlend !== '無') {
      if (!groups.has(p.busBlend)) {
        groups.set(p.busBlend, [])
      }
      groups.get(p.busBlend)!.push(p)
    }
  })

  const result: BusGroup[] = Array.from(groups.entries())
    .map(([busName, participants]) => ({
      busName,
      participants
    }))
    .sort((a, b) => extractNumber(a.busName) - extractNumber(b.busName))

  return result
})

const tableGroups = computed(() => {
  if (!Array.isArray(participants.value)) {
    console.error('participants 不是陣列:', participants.value)
    return []
  }

  const groups = new Map<string, GanhuParticipant[]>()

  participants.value.forEach(p => {
    if (p.table && p.table !== '無' && p.table !== '無用餐') {
      if (!groups.has(p.table)) {
        groups.set(p.table, [])
      }
      groups.get(p.table)!.push(p)
    }
  })

  const result: BusGroup[] = Array.from(groups.entries())
    .map(([busName, participants]) => ({
      busName,
      participants
    }))
    .sort((a, b) => extractNumber(a.busName) - extractNumber(b.busName))

  return result
})

const totalBusGoCount = computed(() => {
  return busGroups.value.reduce((total, group) => total + group.participants.length, 0)
})

const totalBusBlendCount = computed(() => {
  return busBlendGroups.value.reduce((total, group) => total + group.participants.length, 0)
})

const totalDiningCount = computed(() => {
  return tableGroups.value.reduce((total, group) => total + group.participants.length, 0)
})

// 區域排序
const districtOrder = ['一區', '二區', '三區', '四區']

// 將同一車次的名單再依區別分組
const groupByDistrict = (list: GanhuParticipant[]) => {
  const groups: { district: string, participants: GanhuParticipant[] }[] = []

  for (const district of districtOrder) {
    const ps = list.filter(p => p.districtName === district)
    if (ps.length > 0) {
      groups.push({ district, participants: ps })
    }
  }

  const others = new Map<string, GanhuParticipant[]>()
  list.forEach(p => {
    if (!districtOrder.includes(p.districtName)) {
      if (!others.has(p.districtName)) others.set(p.districtName, [])
      others.get(p.districtName)!.push(p)
    }
  })
  others.forEach((participants, district) => groups.push({ district, participants }))

  return groups
}

// 依區別給予柔和暖色標籤樣式
const getDistrictTagClass = (district: string) => {
  const map: Record<string, string> = {
    '一區': 'district-tag--1',
    '二區': 'district-tag--2',
    '三區': 'district-tag--3',
    '四區': 'district-tag--4'
  }
  return map[district] || 'district-tag--other'
}

const isChild = (identity?: string) => {
  return identity === '7歲~12歲' || identity === '6歲(含)以下' || identity === '12歲以下'
}

const isFriend = (identity?: string) => {
  return identity === '男介朋友' || identity === '女介朋友'
}

const getParticipantCounts = (list: GanhuParticipant[]) => {
  const childCount = list.filter(p => isChild(p.identity)).length
  const adultCount = list.length - childCount
  return {
    adultCount,
    childCount,
    totalCount: adultCount + childCount
  }
}

const getBusLeader = (busName: string) => {
  // if (busName.includes('一車')) return '車長：人溢、劍弘(配搭)'
  // if (busName.includes('二車')) return '車長：耀哲、仰恩(配搭)'
  if (busName.includes('一車')) return ''
  if (busName.includes('二車')) return ''
  return ''
}

const loadData = async () => {
  loading.value = true
  errorMessage.value = ''
  try {
    const data = await fetchGanhuParticipants()
    console.log('API 回傳資料:', data)

    if (Array.isArray(data)) {
      participants.value = data
    } else if (data && typeof data === 'object') {
      const possibleArray = Object.values(data).find(val => Array.isArray(val))
      if (possibleArray) {
        participants.value = possibleArray as GanhuParticipant[]
      } else {
        console.error('無法從回傳資料中找到陣列')
        errorMessage.value = '資料格式錯誤'
      }
    } else {
      console.error('未預期的資料格式:', typeof data)
      errorMessage.value = '資料格式錯誤'
    }
  } catch (error) {
    console.error('載入數據失敗:', error)
    errorMessage.value = '載入失敗，請稍後再試'
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  const fontId = 'g2-warm-fonts'
  if (!document.getElementById(fontId)) {
    const fontLink = document.createElement('link')
    fontLink.id = fontId
    fontLink.rel = 'stylesheet'
    fontLink.href = 'https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;600;700&family=Noto+Serif+TC:wght@600;700&display=swap'
    document.head.appendChild(fontLink)
  }
  loadData()
})

// ===== 個人查詢（右下角浮動按鈕與頁首快速查詢） =====
const showMyInfo = ref(false)
const selectedIndex = ref<number | null>(null)

// 以 index 當 value，避免同名衝突
const nameOptions = computed(() => {
  if (!Array.isArray(participants.value)) return []
  return participants.value.map((p, index) => ({
    label: p.districtName ? `${p.name}（${p.districtName}）` : p.name,
    value: index
  }))
})

const myInfo = computed(() => {
  if (selectedIndex.value === null) return null
  return participants.value[selectedIndex.value] ?? null
})

const isEmptyValue = (val?: string) => !val || val === '無' || val === '無需搭車' || val === '無用餐'

// 自訂分頁標籤（含溫馨小圖示）
const renderTabIcon = (type: 'departure' | 'blend' | 'table') => {
  if (type === 'departure') {
    return h(
      'svg',
      {
        class: 'tab-icon',
        viewBox: '0 0 24 24',
        fill: 'none',
        stroke: 'currentColor',
        'stroke-width': '2',
        'stroke-linecap': 'round',
        'stroke-linejoin': 'round',
        'aria-hidden': 'true'
      },
      [
        h('path', { d: 'M8 6v6' }),
        h('path', { d: 'M15 6v6' }),
        h('path', { d: 'M2 12h19.6' }),
        h('path', {
          d: 'M18 18h3s.5-1.7.8-2.8c.1-.4.2-.8.2-1.2 0-.4-.1-.8-.2-1.2l-1.4-5C20.1 6.8 19.1 6 18 6H4a2 2 0 0 0-2 2v10h3'
        }),
        h('circle', { cx: '7', cy: '18', r: '2' }),
        h('path', { d: 'M9 18h5' }),
        h('circle', { cx: '16', cy: '18', r: '2' })
      ]
    )
  }
  if (type === 'blend') {
    return h(
      'svg',
      {
        class: 'tab-icon',
        viewBox: '0 0 24 24',
        fill: 'none',
        stroke: 'currentColor',
        'stroke-width': '2',
        'stroke-linecap': 'round',
        'stroke-linejoin': 'round',
        'aria-hidden': 'true'
      },
      [
        h('circle', { cx: '12', cy: '12', r: '4' }),
        h('path', { d: 'M12 2v2' }),
        h('path', { d: 'M12 20v2' }),
        h('path', { d: 'm4.93 4.93 1.41 1.41' }),
        h('path', { d: 'm17.66 17.66 1.41 1.41' }),
        h('path', { d: 'M2 12h2' }),
        h('path', { d: 'M20 12h2' }),
        h('path', { d: 'm6.34 17.66-1.41 1.41' }),
        h('path', { d: 'm19.07 4.93-1.41 1.41' })
      ]
    )
  }
  return h(
    'svg',
    {
      class: 'tab-icon',
      viewBox: '0 0 24 24',
      fill: 'none',
      stroke: 'currentColor',
      'stroke-width': '2',
      'stroke-linecap': 'round',
      'stroke-linejoin': 'round',
      'aria-hidden': 'true'
    },
    [
      h('path', { d: 'M3 2v7c0 1.1.9 2 2 2h4a2 2 0 0 0 2-2V2' }),
      h('path', { d: 'M7 2v20' }),
      h('path', { d: 'M21 15V2a5 5 0 0 0-5 5v6c0 1.1.9 2 2 2h3Zm0 0v7' })
    ]
  )
}

const renderDepartureTab = () => h('span', { class: 'tab-label' }, [renderTabIcon('departure'), h('span', '出發')])
const renderBlendTab = () => h('span', { class: 'tab-label' }, [renderTabIcon('blend'), h('span', '去相調')])
const renderTableTab = () => h('span', { class: 'tab-label' }, [renderTabIcon('table'), h('span', '桌位')])

const openMyInfo = () => {
  showMyInfo.value = true
}
</script>

<template>
  <n-config-provider :theme-overrides="warmThemeOverrides">
    <div class="outing-page">
      <!-- 柔和晨光氛圍背景 -->
      <div class="ambient-glow ambient-glow--top" aria-hidden="true" />
      <div class="ambient-glow ambient-glow--side" aria-hidden="true" />

      <div class="page-container">
        <!-- 溫馨頁首歡迎區 -->
        <header class="hero-card">

          <h1 class="hero-title">
            12/06 港湖集中
          </h1>
          <p class="hero-subtitle">
            平安喜樂一同出遊，輕鬆查看搭車與餐桌位置
          </p>

          <button type="button" class="hero-lookup-btn" @click="openMyInfo">
            <svg class="btn-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"
              stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <circle cx="11" cy="11" r="7" />
              <path d="m20 20-3.5-3.5" />
            </svg>
            <span>快速查詢我的車次與桌位</span>
          </button>
        </header>

        <!-- 溫馨分頁導覽 -->
        <n-tabs v-model:value="activeTab" type="segment" animated size="large" class="warm-tabs">
          <!-- 去程 Tab -->
          <n-tab-pane name="departure" :tab="renderDepartureTab">
            <section class="tab-section">
              <div class="section-header">
                <div class="route-pill">
                  <span>東湖</span>
                  <svg class="route-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"
                    stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                    <path d="M5 12h14" />
                    <path d="m13 6 6 6-6 6" />
                  </svg>
                  <span>信基</span>
                </div>
                <h2 class="section-title">
                  去程搭車名單
                </h2>
                <p v-if="totalBusGoCount > 0" class="section-meta">
                  共 {{ busGroups.length }} 車・{{ totalBusGoCount }} 位同行
                </p>
              </div>

              <n-spin :show="loading" stroke="#C26A3D">
                <div v-if="errorMessage && !loading" class="empty-box">
                  <n-empty :description="errorMessage" />
                </div>

                <div v-else-if="busGroups.length === 0 && !loading" class="empty-box">
                  <n-empty description="目前尚無去程車次資料" />
                </div>

                <div v-else class="card-list">
                  <article v-for="group in busGroups" :key="group.busName" class="warm-card">
                    <div class="card-header">
                      <div class="card-title-wrap">
                        <div class="card-icon card-icon--bus" aria-hidden="true">
                          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"
                            stroke-linecap="round" stroke-linejoin="round">
                            <path d="M8 6v6" />
                            <path d="M15 6v6" />
                            <path d="M2 12h19.6" />
                            <path
                              d="M18 18h3s.5-1.7.8-2.8c.1-.4.2-.8.2-1.2 0-.4-.1-.8-.2-1.2l-1.4-5C20.1 6.8 19.1 6 18 6H4a2 2 0 0 0-2 2v10h3" />
                            <circle cx="7" cy="18" r="2" />
                            <path d="M9 18h5" />
                            <circle cx="16" cy="18" r="2" />
                          </svg>
                        </div>
                        <div>
                          <h3 class="card-title">
                            {{ group.busName }}
                          </h3>
                          <p v-if="getBusLeader(group.busName)" class="bus-leader">
                            {{ getBusLeader(group.busName) }}
                          </p>
                        </div>
                      </div>

                      <div class="count-wrap">
                        <span class="count-pill"
                          :class="{ 'count-pill--overload': getParticipantCounts(group.participants).totalCount > 42 }">
                          共 {{ getParticipantCounts(group.participants).totalCount }} 人
                        </span>
                        <span v-if="getParticipantCounts(group.participants).totalCount > 42" class="overload-pill">
                          超載 {{ getParticipantCounts(group.participants).totalCount - 42 }} 位
                        </span>
                      </div>
                    </div>

                    <div class="card-body">
                      <div v-for="districtGroup in groupByDistrict(group.participants)" :key="districtGroup.district"
                        class="district-row">
                        <span class="district-tag" :class="getDistrictTagClass(districtGroup.district)">
                          {{ districtGroup.district }}
                        </span>
                        <div class="member-list">
                          <template v-for="(participant, index) in districtGroup.participants"
                            :key="`${participant.name}-${index}`">
                            <span class="member-name"
                              :class="{ 'member-name--friend': isFriend(participant.identity) }">
                              {{ participant.name }}<span v-if="isFriend(participant.identity)"
                                class="friend-badge">(福)</span>
                            </span><span v-if="index < districtGroup.participants.length - 1" class="member-sep">
                              、
                            </span>
                          </template>
                        </div>
                      </div>
                    </div>
                  </article>
                </div>
              </n-spin>
            </section>
          </n-tab-pane>

          <!-- 去餐廳 Tab -->
          <n-tab-pane name="blend" :tab="renderBlendTab">
            <section class="tab-section">
              <div class="section-header">
                <div class="route-pill route-pill--blend">
                  <span>信基</span>
                  <svg class="route-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"
                    stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                    <path d="M5 12h14" />
                    <path d="m13 6 6 6-6 6" />
                  </svg>
                  <span>餐廳</span>
                </div>
                <h2 class="section-title">
                  相調搭車名單
                </h2>
                <p v-if="totalBusBlendCount > 0" class="section-meta">
                  共 {{ busBlendGroups.length }} 車・{{ totalBusBlendCount }} 位同行
                </p>
              </div>

              <n-spin :show="loading" stroke="#C26A3D">
                <div v-if="errorMessage && !loading" class="empty-box">
                  <n-empty :description="errorMessage" />
                </div>

                <div v-else-if="busBlendGroups.length === 0 && !loading" class="empty-box">
                  <n-empty description="目前尚無相調車次資料" />
                </div>

                <div v-else class="card-list">
                  <article v-for="group in busBlendGroups" :key="group.busName" class="warm-card">
                    <div class="card-header">
                      <div class="card-title-wrap">
                        <div class="card-icon card-icon--blend" aria-hidden="true">
                          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"
                            stroke-linecap="round" stroke-linejoin="round">
                            <path d="M8 6v6" />
                            <path d="M15 6v6" />
                            <path d="M2 12h19.6" />
                            <path
                              d="M18 18h3s.5-1.7.8-2.8c.1-.4.2-.8.2-1.2 0-.4-.1-.8-.2-1.2l-1.4-5C20.1 6.8 19.1 6 18 6H4a2 2 0 0 0-2 2v10h3" />
                            <circle cx="7" cy="18" r="2" />
                            <path d="M9 18h5" />
                            <circle cx="16" cy="18" r="2" />
                          </svg>
                        </div>
                        <div>
                          <h3 class="card-title">
                            {{ group.busName }}
                          </h3>
                          <p v-if="getBusLeader(group.busName)" class="bus-leader">
                            {{ getBusLeader(group.busName) }}
                          </p>
                        </div>
                      </div>

                      <div class="count-wrap">
                        <span class="count-pill"
                          :class="{ 'count-pill--overload': getParticipantCounts(group.participants).totalCount > 42 }">
                          共 {{ getParticipantCounts(group.participants).totalCount }} 人
                        </span>
                        <span v-if="getParticipantCounts(group.participants).totalCount > 42" class="overload-pill">
                          超載 {{ getParticipantCounts(group.participants).totalCount - 42 }} 位
                        </span>
                      </div>
                    </div>

                    <div class="card-body">
                      <div v-for="districtGroup in groupByDistrict(group.participants)" :key="districtGroup.district"
                        class="district-row">
                        <span class="district-tag" :class="getDistrictTagClass(districtGroup.district)">
                          {{ districtGroup.district }}
                        </span>
                        <div class="member-list">
                          <template v-for="(participant, index) in districtGroup.participants"
                            :key="`${participant.name}-${index}`">
                            <span class="member-name"
                              :class="{ 'member-name--friend': isFriend(participant.identity) }">
                              {{ participant.name }}<span v-if="isFriend(participant.identity)"
                                class="friend-badge">(福)</span>
                            </span><span v-if="index < districtGroup.participants.length - 1" class="member-sep">
                              、
                            </span>
                          </template>
                        </div>
                      </div>
                    </div>
                  </article>
                </div>
              </n-spin>
            </section>
          </n-tab-pane>

          <!-- 桌次名單 Tab -->
          <n-tab-pane name="table" :tab="renderTableTab">
            <section class="tab-section">
              <div class="section-header">
                <div class="route-pill route-pill--dining">
                  <!-- <span>溫馨愛筵</span> -->
                </div>
                <h2 class="section-title">
                  桌次名單
                </h2>
                <p v-if="totalDiningCount > 0" class="section-meta">
                  共 {{ tableGroups.length }} 桌・{{ totalDiningCount }} 人用餐
                </p>

                <!-- 柔和色標圖例 -->
                <div class="legend-bar">
                  <span class="legend-item">
                    <span class="highlight-child legend-swatch">
                      兒童
                    </span>
                  </span>
                  <span class="legend-item">
                    <span class="highlight-friend legend-swatch">
                      福音朋友 (福)
                    </span>
                  </span>
                </div>
              </div>

              <n-spin :show="loading" stroke="#C26A3D">
                <div v-if="errorMessage && !loading" class="empty-box">
                  <n-empty :description="errorMessage" />
                </div>

                <div v-else-if="tableGroups.length === 0 && !loading" class="empty-box">
                  <n-empty description="目前尚無桌次資料" />
                </div>

                <div v-else class="card-list">
                  <article v-for="group in tableGroups" :key="group.busName" class="warm-card warm-card--table">
                    <div class="card-header">
                      <div class="card-title-wrap">
                        <div class="card-icon card-icon--table" aria-hidden="true">
                          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"
                            stroke-linecap="round" stroke-linejoin="round">
                            <path d="M3 2v7c0 1.1.9 2 2 2h4a2 2 0 0 0 2-2V2" />
                            <path d="M7 2v20" />
                            <path d="M21 15V2a5 5 0 0 0-5 5v6c0 1.1.9 2 2 2h3Zm0 0v7" />
                          </svg>
                        </div>
                        <h3 class="card-title">
                          {{ group.busName }}
                        </h3>
                      </div>

                      <div class="count-wrap">
                        <span class="count-pill count-pill--table">
                          共 {{ getParticipantCounts(group.participants).totalCount }} 人
                        </span>
                      </div>
                    </div>

                    <div class="card-body table-members">
                      <template v-for="(participant, index) in group.participants"
                        :key="`${participant.name}-${index}`">
                        <span class="table-member-name" :class="{
                          'highlight-child': isChild(participant.identity),
                          'highlight-friend': isFriend(participant.identity)
                        }">
                          {{ participant.name }}{{ isFriend(participant.identity) ? '(福)' : '' }}
                        </span><span v-if="index < group.participants.length - 1" class="member-sep">
                          、
                        </span>
                      </template>
                    </div>
                  </article>
                </div>
              </n-spin>
            </section>
          </n-tab-pane>
        </n-tabs>

        <footer class="page-footer">
          願主祝福每一次相調出遊，滿有喜樂與平安
        </footer>
      </div>

      <!-- 返回頂部按鈕 -->
      <n-back-top :right="24" :bottom="28" />

      <!-- 右下角浮動按鈕：查詢個人車次/桌次 -->
      <n-float-button :right="22" :bottom="92" type="primary" :width="68" :height="68" shape="circle"
        class="warm-float-btn" @click="openMyInfo">
        <span class="float-btn-text">
          查我的<br>位置在哪
        </span>
      </n-float-button>

      <!-- 個人資訊視窗 -->
      <n-modal v-model:show="showMyInfo" preset="card"
        :style="{ maxWidth: '420px', width: '92%', borderRadius: '24px' }" :header-style="{ padding: '22px 22px 10px' }"
        :content-style="{ padding: '8px 22px 24px' }" :bordered="false">
        <template #header>
          <div class="modal-title-wrap">
            <span class="modal-title-dot" aria-hidden="true" />
            <span class="modal-title-text">
              查詢我的車次與桌次
            </span>
          </div>
        </template>

        <div class="modal-body">
          <n-select v-model:value="selectedIndex" :options="nameOptions" placeholder="請輸入或選擇你的名字" filterable clearable
            size="large" />

          <div v-if="myInfo" class="my-pass-card">
            <div class="my-pass-header">
              <div class="info-name">
                {{ myInfo.name }}
              </div>
              <span v-if="myInfo.districtName" class="district-tag" :class="getDistrictTagClass(myInfo.districtName)">
                {{ myInfo.districtName }}
              </span>
            </div>

            <div class="my-pass-divider" />

            <div class="my-pass-rows">
              <div class="info-row">
                <div class="info-label-group">
                  <span class="info-label">
                    去程車
                  </span>
                  <span class="info-sublabel">
                    東湖 → 信基
                  </span>
                </div>
                <span v-if="!isEmptyValue(myInfo.busGo)" class="info-pill info-pill--go">
                  {{ myInfo.busGo }}
                </span>
                <span v-else class="info-empty">
                  無需搭車
                </span>
              </div>

              <div class="info-row">
                <div class="info-label-group">
                  <span class="info-label">
                    相調車
                  </span>
                  <span class="info-sublabel">
                    信基 → 餐廳
                  </span>
                </div>
                <span v-if="!isEmptyValue(myInfo.busBlend)" class="info-pill info-pill--blend">
                  {{ myInfo.busBlend }}
                </span>
                <span v-else class="info-empty">
                  無需搭車
                </span>
              </div>

              <div class="info-row">
                <div class="info-label-group">
                  <span class="info-label">
                    餐桌位
                  </span>
                  <span class="info-sublabel">
                    溫馨愛筵
                  </span>
                </div>
                <span v-if="!isEmptyValue(myInfo.table)" class="info-pill info-pill--table">
                  {{ myInfo.table }}
                </span>
                <span v-else class="info-empty">
                  無用餐
                </span>
              </div>
            </div>

            <div class="my-pass-note">
              祝您今日出遊平安喜樂、享受美好相調
            </div>
          </div>

          <div v-else class="modal-empty">
            <div class="modal-empty-icon" aria-hidden="true">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"
                stroke-linejoin="round">
                <path
                  d="M19 14c1.49-1.46 3-3.21 3-5.5A5.5 5.5 0 0 0 16.5 3c-1.76 0-3 .5-4.5 2-1.5-1.5-2.74-2-4.5-2A5.5 5.5 0 0 0 2 8.5c0 2.3 1.5 4.05 3 5.5l7 7Z" />
              </svg>
            </div>
            <div class="modal-empty-title">
              請選擇你的名字
            </div>
            <div class="modal-empty-desc">
              輸入關鍵字或點選名單，立即顯示你的車次與桌位
            </div>
          </div>
        </div>
      </n-modal>
    </div>
  </n-config-provider>
</template>

<style scoped>
.outing-page {
  min-height: 100vh;
  position: relative;
  overflow-x: hidden;
  background: linear-gradient(180deg, #FFF9F1 0%, #FDF2E5 45%, #FAF0E4 100%);
  color: #3E2F26;
  font-family: 'Noto Sans TC', 'PingFang TC', 'Microsoft JhengHei', sans-serif;
}

/* 柔和陽光暈染 */
.ambient-glow {
  position: fixed;
  border-radius: 9999px;
  pointer-events: none;
  z-index: 0;
  filter: blur(60px);
}

.ambient-glow--top {
  width: 340px;
  height: 340px;
  top: -120px;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(247, 198, 138, 0.36);
}

.ambient-glow--side {
  width: 260px;
  height: 260px;
  bottom: 10%;
  right: -90px;
  background: rgba(169, 206, 174, 0.22);
}

.page-container {
  position: relative;
  z-index: 1;
  max-width: 720px;
  margin: 0 auto;
  padding: 20px 14px 124px;
}

/* 頁首歡迎卡 */
.hero-card {
  position: relative;
  text-align: center;
  padding: 26px 20px 24px;
  margin-bottom: 18px;
  border-radius: 26px;
  background: linear-gradient(145deg, rgba(255, 253, 249, 0.96) 0%, rgba(255, 245, 232, 0.94) 100%);
  border: 1px solid #F0DFCC;
  box-shadow: 0 12px 32px rgba(154, 102, 58, 0.08);
}

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 5px 14px;
  border-radius: 999px;
  background: #FCECD8;
  color: #A85426;
  font-size: 0.82rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  margin-bottom: 12px;
}

.hero-badge-icon {
  width: 15px;
  height: 15px;
  color: #D07D3E;
}

.hero-title {
  margin: 0;
  font-family: 'Noto Serif TC', 'Noto Sans TC', serif;
  font-size: clamp(1.65rem, 5.5vw, 2.15rem);
  font-weight: 700;
  color: #3C2A1E;
  letter-spacing: 0.05em;
  line-height: 1.3;
}

.hero-subtitle {
  margin: 8px 0 18px;
  font-size: 0.95rem;
  color: #7D6656;
  line-height: 1.6;
}

.hero-lookup-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 10px 22px;
  border: none;
  border-radius: 999px;
  background: linear-gradient(135deg, #CE7543 0%, #B85A2D 100%);
  color: #FFFDF9;
  font-size: 0.94rem;
  font-weight: 600;
  letter-spacing: 0.03em;
  cursor: pointer;
  box-shadow: 0 6px 18px rgba(184, 90, 45, 0.28);
  transition: transform 0.2s ease, box-shadow 0.2s ease, filter 0.2s ease;
}

.hero-lookup-btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 8px 22px rgba(184, 90, 45, 0.36);
  filter: brightness(1.03);
}

.hero-lookup-btn:active {
  transform: translateY(0);
}

.btn-icon {
  width: 17px;
  height: 17px;
}

/* Tabs */
.warm-tabs :deep(.n-tabs-rail) {
  padding: 5px;
  border-radius: 18px;
  border: 1px solid #EBDAC6;
  box-shadow: inset 0 1px 3px rgba(133, 91, 56, 0.06);
}

.warm-tabs :deep(.n-tabs-capsule) {
  border-radius: 14px;
  box-shadow: 0 4px 12px rgba(154, 102, 58, 0.12);
}

.warm-tabs :deep(.tab-label) {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 0.98rem;
}

.warm-tabs :deep(.tab-icon) {
  width: 17px;
  height: 17px;
  flex-shrink: 0;
}

/* Section 標題區 */
.tab-section {
  padding-top: 18px;
}

.section-header {
  text-align: center;
  margin-bottom: 18px;
}

.route-pill {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 5px 15px;
  border-radius: 999px;
  background: #EAF4EC;
  color: #366C48;
  font-size: 0.86rem;
  font-weight: 600;
  margin-bottom: 8px;
}

.route-pill--blend {
  background: #FDEFD9;
  color: #A65B22;
}

.route-pill--dining {
  background: #FCE9DF;
  color: #B24F2E;
}

.route-arrow {
  width: 15px;
  height: 15px;
}

.section-title {
  margin: 0;
  font-family: 'Noto Serif TC', 'Noto Sans TC', serif;
  font-size: 1.35rem;
  font-weight: 700;
  color: #3E2D22;
  letter-spacing: 0.04em;
}

.section-meta {
  margin: 5px 0 0;
  font-size: 0.9rem;
  color: #846E5F;
}

/* 桌位圖例 */
.legend-bar {
  display: inline-flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 10px;
  margin-top: 12px;
  padding: 6px 14px;
  border-radius: 999px;
  background: rgba(255, 253, 249, 0.8);
  border: 1px solid #EFE2D2;
}

.legend-item {
  display: inline-flex;
  align-items: center;
  font-size: 0.82rem;
}

.legend-swatch {
  font-size: 0.8rem;
}

/* 卡片清單 */
.card-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.empty-box {
  padding: 40px 16px;
  border-radius: 22px;
  background: rgba(255, 253, 249, 0.86);
  border: 1px dashed #E5D4C0;
}

.warm-card {
  background: rgba(255, 253, 249, 0.95);
  border: 1px solid #EFE2D2;
  border-radius: 22px;
  box-shadow: 0 8px 24px rgba(145, 98, 57, 0.07);
  overflow: hidden;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.warm-card:hover {
  box-shadow: 0 12px 28px rgba(145, 98, 57, 0.11);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  padding: 16px 18px 14px;
  background: linear-gradient(180deg, #FFF8EE 0%, #FFFDF9 100%);
  border-bottom: 1px solid #F4E9DC;
}

.card-title-wrap {
  display: flex;
  align-items: center;
  gap: 12px;
  min-width: 0;
}

.card-icon {
  width: 40px;
  height: 40px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.card-icon svg {
  width: 20px;
  height: 20px;
}

.card-icon--bus {
  background: #EAF4EC;
  color: #3D7750;
}

.card-icon--blend {
  background: #FDEFD8;
  color: #BC6B28;
}

.card-icon--table {
  background: #FCE9DE;
  color: #BD5932;
}

.card-title {
  margin: 0;
  font-size: 1.15rem;
  font-weight: 700;
  color: #3E2D22;
  line-height: 1.3;
}

.bus-leader {
  margin: 3px 0 0;
  font-size: 0.86rem;
  color: #846E5F;
  font-weight: 400;
}

.count-wrap {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: 6px;
  flex-shrink: 0;
}

.count-pill {
  padding: 5px 12px;
  border-radius: 999px;
  background: #F6ECE0;
  color: #6B5342;
  font-size: 0.88rem;
  font-weight: 600;
}

.count-pill--table {
  background: #FCECE2;
  color: #A8522A;
}

.count-pill--overload {
  background: #FDEAEA;
  color: #C53939;
}

.overload-pill {
  padding: 4px 10px;
  border-radius: 999px;
  background: #D94848;
  color: #FFFDF9;
  font-size: 0.8rem;
  font-weight: 700;
}

.card-body {
  padding: 14px 18px 18px;
}

/* 區別分組名單 */
.district-row {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  padding: 9px 0;
}

.district-row+.district-row {
  border-top: 1px dashed #F0E4D6;
}

.district-tag {
  flex-shrink: 0;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 3px 10px;
  margin-top: 2px;
  border-radius: 999px;
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.03em;
}

.district-tag--1 {
  background: #FDEFD8;
  color: #A25A1E;
}

.district-tag--2 {
  background: #E8F4EB;
  color: #346B46;
}

.district-tag--3 {
  background: #FCEAE6;
  color: #A94B3A;
}

.district-tag--4 {
  background: #F3EEDB;
  color: #7D6424;
}

.district-tag--other {
  background: #F1E8DF;
  color: #6C5A4E;
}

.member-list {
  flex: 1;
  font-size: 1rem;
  line-height: 1.85;
  color: #46352B;
  word-break: keep-all;
}

.member-name {
  display: inline;
}

.member-name--friend {
  color: #A8501F;
  font-weight: 500;
}

.friend-badge {
  font-size: 0.86em;
  color: #C2632C;
  margin-left: 1px;
}

.member-sep {
  color: #BBA796;
}

/* 桌位名單 */
.table-members {
  font-size: 1.02rem;
  line-height: 2.05;
  color: #46352B;
}

.table-member-name {
  display: inline;
}

.highlight-child {
  display: inline-block;
  background-color: #E5F4E8;
  color: #2C6B3F;
  padding: 1px 8px;
  border-radius: 999px;
  font-weight: 600;
  line-height: 1.55;
  border: 1px solid #C8E6CF;
}

.highlight-friend {
  display: inline-block;
  background-color: #FDEBD6;
  color: #B05018;
  padding: 1px 8px;
  border-radius: 999px;
  font-weight: 600;
  line-height: 1.55;
  border: 1px solid #F7D4AE;
}

/* 頁尾祝福語 */
.page-footer {
  text-align: center;
  margin-top: 34px;
  font-size: 0.88rem;
  color: #9A8474;
  letter-spacing: 0.04em;
}

/* 浮動按鈕文字 */
.float-btn-text {
  font-size: 0.78rem;
  font-weight: 600;
  line-height: 1.25;
  text-align: center;
  color: #FFFDF9;
}

/* 查詢視窗 */
.modal-title-wrap {
  display: flex;
  align-items: center;
  gap: 9px;
}

.modal-title-dot {
  width: 10px;
  height: 10px;
  border-radius: 999px;
  background: linear-gradient(135deg, #D98650 0%, #B85A2D 100%);
}

.modal-title-text {
  font-family: 'Noto Serif TC', 'Noto Sans TC', serif;
  font-size: 1.15rem;
  font-weight: 700;
  color: #3E2D22;
}

.modal-body {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

/* 個人出遊小卡 */
.my-pass-card {
  padding: 18px;
  border-radius: 18px;
  background: linear-gradient(180deg, #FFFDF9 0%, #FDF4E9 100%);
  border: 1px solid #EEDCC9;
  box-shadow: 0 6px 18px rgba(154, 102, 58, 0.08);
}

.my-pass-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
}

.info-name {
  font-family: 'Noto Serif TC', 'Noto Sans TC', serif;
  font-size: 1.35rem;
  font-weight: 700;
  color: #3C2A1E;
}

.my-pass-divider {
  height: 1px;
  margin: 14px 0;
  background: repeating-linear-gradient(to right,
      #E6D3BF 0,
      #E6D3BF 6px,
      transparent 6px,
      transparent 11px);
}

.my-pass-rows {
  display: flex;
  flex-direction: column;
  gap: 13px;
}

.info-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.info-label-group {
  display: flex;
  flex-direction: column;
}

.info-label {
  font-size: 0.96rem;
  font-weight: 600;
  color: #4D3B30;
}

.info-sublabel {
  font-size: 0.76rem;
  color: #9A8474;
}

.info-pill {
  padding: 6px 14px;
  border-radius: 999px;
  font-size: 0.96rem;
  font-weight: 700;
  letter-spacing: 0.02em;
}

.info-pill--go {
  background: #E6F4E9;
  color: #2E6B41;
}

.info-pill--blend {
  background: #FDEFD8;
  color: #A85B1E;
}

.info-pill--table {
  background: #FCE8DD;
  color: #B44F27;
}

.info-empty {
  font-size: 0.9rem;
  color: #A59182;
}

.my-pass-note {
  margin-top: 16px;
  padding-top: 12px;
  border-top: 1px solid #F1E3D4;
  text-align: center;
  font-size: 0.82rem;
  color: #9A7D68;
}

/* 查詢視窗空白引導 */
.modal-empty {
  text-align: center;
  padding: 26px 14px 20px;
  border-radius: 18px;
  background: #FAF2E8;
  border: 1px dashed #E8D5C0;
}

.modal-empty-icon {
  width: 48px;
  height: 48px;
  margin: 0 auto 10px;
  border-radius: 999px;
  background: #FCE8D8;
  color: #C26A3D;
  display: flex;
  align-items: center;
  justify-content: center;
}

.modal-empty-icon svg {
  width: 22px;
  height: 22px;
}

.modal-empty-title {
  font-size: 1rem;
  font-weight: 600;
  color: #4D3B30;
}

.modal-empty-desc {
  margin-top: 4px;
  font-size: 0.85rem;
  color: #8D7869;
  line-height: 1.5;
}

@media (max-width: 480px) {
  .page-container {
    padding: 14px 12px 118px;
  }

  .hero-card {
    padding: 22px 16px 20px;
    border-radius: 22px;
  }

  .card-header {
    padding: 14px 14px 12px;
  }

  .card-body {
    padding: 12px 14px 16px;
  }

  .district-row {
    gap: 8px;
  }
}
</style>
