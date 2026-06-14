# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

**女帝起居注** (Empress's Daily Chronicle) — 人生史书系统。PWA 可安装到手机主屏幕，完全离线，数据存 localStorage。

## 核心架构：单文件应用

```
index.html          ← ⭐ 整个应用（961 行），唯一运行文件
├── <style>         → CSS 变量 + 全部样式（行 33–332）
├── <body>          → HTML 结构（行 334–774）——三栏 Tab、四柱任务、目标管理、分析面板
└── <script>        → 全部逻辑（行 775–958）——IIFE 包裹，无外部依赖

design-system/
  MASTER.md         → 设计系统主文件（科学文学主义 v2.0，24 色令牌）
  pages/            → 五个页面的设计规范（页面规范 > MASTER 条目）
    components.md   → 通用组件规范

tailwind.config.ts  → 设计令牌参考文件（index.html 内联了相同的 CSS 变量，不依赖 Tailwind）

src/                → React 原型代码（不是实际运行的 app，仅作组件设计参考）
```

**关键认识**：`src/` 是 React 原型，`index.html` 是真正的产品。修改功能只改 `index.html`。

### 页面 Tab（index.html 内三栏切换）

| Tab | `data-tab` | DOM id | 渲染函数 | 职责 |
|-----|-----------|--------|----------|------|
| 紫宸殿 | `checkin` | `checkin-content` | `renderTasks()`, `renderReview()` | 每日打卡 + 起居注/帝师 |
| 司天监 | `analysis` | `analysis-content` | `renderAnalysis()` | 统计图表/趋势/洞察 |
| 存档 | `archives` | `archives-content` | `renderArchives()` | 里程碑/史料卡片 |

### localStorage 键名（Schema v3）

| Key | 内容 | 增删频率 |
|-----|------|---------|
| `tasks` | `Task[]` | 高频读写 |
| `daily_reviews` | `{ [date]: chronicleHTML }` | 每日 |
| `goals` | `Goal[]` | 低频 |
| `user_profile` | `{ title, name, avatar, identity }` | 低频 |
| `milestones` | `Milestone[]` | 自动检测写入 |
| `growth_states` | `State[]` | 每日 |
| `npc_eval_log` | `Log[]` | 每次渲染 |
| `last_active_date` | `string` | 每次渲染 |
| `auto_backup_YYYYMMDD` | 全量快照 | 每日（保留 7 份） |

### Task 结构

```js
{
  id: "task_...",           // 自动生成
  name: "阅读",             // 用户输入的任务名
  pillar: "经世",           // 四柱之一
  frequency: "daily",       // 固定 daily
  done: true,               // 派生自 history[today]。不直接存储
  history: { "2026-06-13": true, ... },  // 日期 → 是否完成
  goalId: string | null     // 关联目标
}
```

### 核心函数速查（按调用链）

**数据层**：`loadData()` → `checkDailyRefresh()` → `refreshAllTaskDoneStatus()` → `autoBackup()`
**写操作**：`addTask()` / `toggleTask(id)` / `deleteTask(id)` → `saveTasksDebounced()` → `saveTasks()` + `renderAll()`
**计算**：`calcGlobalStreak(date)` / `calcTodayRate(date)` / `calcGrowthState()` / `calcKeyMetrics()` / `calcStabilityIndex()`
**NPC 系统**：`chronicleToday(date)` - 简（史官）→ `tutorAdvise()` - 玄（帝师）→ `chamberlainGreet()` - 晴（内侍）
**渲染**：`renderAll()` → 按 `activeTab` 分发 → `renderTasks/renderReview/renderAnalysis/renderArchives`

### 渲染触发点

`renderAll()` 是唯一入口。修改数据后必须调用。调用场景：
- 页面初始化 `init()`
- `addTask()`, `toggleTask()`, `deleteTask()`
- 日期导航 `goToPreviousDay()` / `goToNextDay()` / `goToToday()`
- Tab 切换 `switchTab()`
- 目标增删、设置保存、数据导入
- 每分钟定时器（检测跨日刷新）

## 设计系统铁律

**科学文学主义**，全部规则见 `design-system/MASTER.md`。

## 开发方式

直接编辑 `index.html`，在浏览器中打开 `index.html` 测试。无构建步骤，无包管理器，无测试框架。
