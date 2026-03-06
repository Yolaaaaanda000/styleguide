# Material Design 3 设计系统文档

> 基于 [Material Design 3 (M3)](https://m3.material.io/) 官方规范整理

---

## 目录

1. [概述](#1-概述)
2. [颜色系统](#2-颜色系统)
3. [排版系统](#3-排版系统)
4. [形状系统](#4-形状系统)
5. [布局与间距](#5-布局与间距)
6. [海拔与深度](#6-海拔与深度)
7. [动效系统](#7-动效系统)
8. [图标](#8-图标)
9. [组件库](#9-组件库)
10. [无障碍设计](#10-无障碍设计)
11. [设计令牌](#11-设计令牌)

---

## 1. 概述

Material Design 3（M3，又称 Material You）是 Google 最新一代设计系统，代表了个性化、自适应和包容性设计的新方向。相比前代，M3 引入了：

- **动态颜色（Dynamic Color）**：从用户壁纸或品牌色自动生成配色方案
- **自适应组件**：跨屏幕尺寸自动调整布局和交互
- **包容性原则**：无障碍设计内建于系统各层级
- **设计令牌（Design Tokens）**：以语义化名称替代硬编码值，实现主题的统一管理

M3 的三大核心子系统：**颜色方案（Color Scheme）、排版（Typography）、形状（Shape）**，自定义这三个维度后会自动反映到所有 M3 组件上。

---

## 2. 颜色系统

### 2.1 五大关键色

整个配色方案建立在五个关键色之上，每个关键色关联一个包含 13 个色调的调色板（Tonal Palette）：

| 关键色 | 用途描述 |
|---|---|
| **Primary（主色）** | 核心品牌色，用于主要按钮、激活状态、高亮组件 |
| **Secondary（辅色）** | 次要 UI 元素，如筛选芯片（Filter Chips） |
| **Tertiary（第三色）** | 对比强调色，平衡主色与辅色，吸引用户注意特定元素 |
| **Neutral（中性色）** | 背景、表面、高对比度文字与图标 |
| **Neutral Variant（中性变体）** | 低对比度文字、图标、边框线 |

### 2.2 颜色角色（Color Roles）

颜色角色是 UI 元素与配色之间的"连接层"，将颜色的视觉含义与使用位置绑定。每种强调色（Primary / Secondary / Tertiary）提供四个配套色调角色：

```
[Color]            → 基础填充色
On [Color]         → 叠加在 [Color] 上的文字/图标
[Color] Container  → 容器填充色（较柔和的色调）
On [Color] Container → 叠加在 Container 上的文字/图标
```

**完整颜色角色表**

| 角色 | 用途 |
|---|---|
| `primary` | 主要动作按钮、激活指示器 |
| `on-primary` | 叠加在 primary 上的文字/图标 |
| `primary-container` | 主色容器填充 |
| `on-primary-container` | 主色容器上的文字/图标 |
| `secondary` | 次要组件（芯片、选项卡） |
| `on-secondary` | 次要色上的文字/图标 |
| `secondary-container` | 次要色容器填充 |
| `on-secondary-container` | 次要色容器上的文字/图标 |
| `tertiary` | 对比强调 |
| `on-tertiary` | 第三色上的文字/图标 |
| `tertiary-container` | 第三色容器 |
| `on-tertiary-container` | 第三色容器上的文字/图标 |
| `surface` | 卡片、菜单、模态框背景 |
| `on-surface` | 表面上的文字/图标 |
| `surface-variant` | 用于区分的表面变体 |
| `outline` | 边框、分隔线 |
| `error` | 错误状态 |
| `on-error` | 错误色上的文字/图标 |

### 2.3 色调调色板（Tonal Palette）

每个关键色对应一个从浅到深共 13 个色调的调色板（Tone 0 = 纯黑，Tone 100 = 纯白）。系统从调色板中选取特定色调分配给颜色角色，确保亮色/暗色模式下的对比度满足无障碍标准（最低 3:1）。

```
Tone 0   → 最深（接近黑色）
Tone 10  → 用于深色模式下的 primary-container
Tone 20  → ...
Tone 40  → 用于亮色模式下的 primary
Tone 80  → 用于深色模式下的 primary
Tone 90  → 用于亮色模式下的 primary-container
Tone 100 → 最浅（接近白色）
```

### 2.4 动态颜色

M3 支持从用户壁纸或自定义图片自动提取主色，通过 Material Theme Builder 工具生成完整配色方案，并以设计令牌形式导出供代码使用。

---

## 3. 排版系统

M3 排版系统定义了 **15 个排版令牌**，分为 5 个类别，每个类别有大（Large）、中（Medium）、小（Small）三个尺寸。

### 3.1 类型比例（Type Scale）

| 令牌 | 字号 | 字重 | 用途 |
|---|---|---|---|
| Display Large | 57px | Regular (400) | 英雄区域、重大数据展示 |
| Display Medium | 45px | Regular (400) | 显著展示区域 |
| Display Small | 36px | Regular (400) | 次级展示 |
| Headline Large | 32px | Regular (400) | 页面主标题 |
| Headline Medium | 28px | Regular (400) | 卡片标题、区域标题 |
| Headline Small | 24px | Regular (400) | 二级标题 |
| Title Large | 22px | Regular (400) | 应用栏标题、对话框标题 |
| Title Medium | 16px | Medium (500) | 列表项标题 |
| Title Small | 14px | Medium (500) | 子标题 |
| Body Large | 16px | Regular (400) | 正文长文本 |
| Body Medium | 14px | Regular (400) | 正文主要内容 |
| Body Small | 12px | Regular (400) | 辅助性正文 |
| Label Large | 14px | Medium (500) | 按钮文字、导航标签 |
| Label Medium | 12px | Medium (500) | 组件内标签文字 |
| Label Small | 11px | Medium (500) | 极小文字、说明文字 |

### 3.2 类别用途说明

- **Display**：页面中最大的文字，用于短小的英雄信息、品牌时刻或重要数据
- **Headline**：介于 Display 与 Title 之间，用于高强调、较短的内容标题
- **Title**：中等强调文字，用于区分内容区块、次级段落
- **Body**：用于应用内较长的文章段落，正文阅读内容
- **Label**：最小的功能性文字，用于组件内标签、按钮文字、图注等

### 3.3 默认字体

M3 默认使用 **Roboto** 字族，仅使用 Regular（400）和 Medium（500）两种字重。实际应用中可替换为品牌字体。

> **注意**：M3 Typography 不提供全局 `defaultFontFamily` 参数，需在每个 TextStyle 中单独设置 `fontFamily`。

---

## 4. 形状系统

### 4.1 形状比例（Shape Scale）

形状用于引导注意力、传达组件状态、表达品牌个性。M3 定义了 5 个圆角级别：

| 等级 | 圆角值 | 典型组件 |
|---|---|---|
| None | 0dp | 全宽组件、分隔线 |
| Extra Small | 4dp | 文本框、工具提示 |
| Small | 8dp | 芯片（Chip）、菜单 |
| Medium | 12dp | 卡片（Card） |
| Large | 16dp | 底部抽屉、侧边栏 |
| Extra Large | 28dp | 浮动操作按钮（FAB） |
| Full | 50% | 圆形按钮、头像 |

### 4.2 形状变形（Shape Morphing）

M3 内置形状变形能力，支持从一种形状平滑动画过渡到另一种形状，为交互状态切换提供视觉反馈。

### 4.3 形状应用原则

- 形状不应影响组件的可读性或可操作性
- 圆角越大，视觉上越轻盈友好；圆角越小，越正式严肃
- 品牌定制时保持内部各组件形状的一致性

---

## 5. 布局与间距

### 5.1 窗口尺寸类别（Window Size Classes）

M3 将所有设备屏幕分为三个断点：

| 类别 | 宽度范围 | 典型设备 |
|---|---|---|
| Compact（紧凑型） | < 600dp | 手机竖屏 |
| Medium（中等型） | 600dp – 840dp | 平板竖屏、可折叠展开态 |
| Expanded（扩展型） | > 840dp | 平板横屏、桌面端 |

### 5.2 自适应布局策略

不同尺寸类别对应不同的导航与布局组件：

| 尺寸类别 | 导航组件 | 布局方式 |
|---|---|---|
| Compact | Navigation Bar（底部导航栏） | 单列布局 |
| Medium | Navigation Rail（侧边导航轨） | 双列布局 |
| Expanded | Navigation Drawer（导航抽屉） | 多列 / 主从布局 |

### 5.3 规范布局（Canonical Layouts）

M3 定义了三种常用规范布局模式：

1. **List-Detail**（列表-详情）：左侧列表，右侧展示详情
2. **Supporting Panel**（辅助面板）：主内容区 + 可收起的辅助信息面板
3. **Feed**（信息流）：响应式网格卡片流

### 5.4 间距规则

- 基础间距单位：**4dp**
- 组件内边距（Padding）：通常为 8dp、12dp、16dp、24dp
- 组件间间距：通常为 8dp、16dp、24dp
- 内容区域水平边距（Margin）：Compact 为 16dp，Medium 为 24dp，Expanded 为 24dp+

---

## 6. 海拔与深度

### 6.1 色调海拔（Tonal Elevation）

M3 主要通过**色调颜色叠加（Tonal Color Overlay）**而非单纯阴影来表达组件层级。海拔越高，表面色调越明显。

| 海拔级别 | 色调叠加强度 | 典型组件 |
|---|---|---|
| Level 0 | 0% | 基础表面（Surface） |
| Level 1 | 5% | 导航栏、卡片默认状态 |
| Level 2 | 8% | 悬浮卡片 |
| Level 3 | 11% | FAB、对话框 |
| Level 4 | 12% | 应用栏（滚动后） |
| Level 5 | 14% | 底部抽屉、导航抽屉 |

### 6.2 阴影

阴影作为补充手段使用，配合色调海拔共同传达组件深度，不单独作为海拔的唯一表达。

---

## 7. 动效系统

### 7.1 设计原则

- **有意义**：动效传递信息，而非单纯装饰
- **自然流畅**：模拟物理世界规律，给用户连续感
- **快速响应**：动效不应延迟用户操作反馈
- **统一语言**：整个产品中保持一致的动效风格

### 7.2 M3 Expressive 物理运动系统

M3 Expressive 引入了基于物理的运动系统，取代旧版基于缓动（Easing）和时长（Duration）的系统：

**空间令牌（Spatial Tokens）**：控制元素在空间中的位移和缩放
**效果令牌（Effects Tokens）**：控制不涉及位移的属性变化（颜色、透明度）

### 7.3 标准过渡模式

| 过渡类型 | 使用场景 |
|---|---|
| **Container Transform** | 元素展开为全页面（卡片 → 详情页） |
| **Shared Axis** | 同层级内容的导航切换（选项卡切换） |
| **Fade Through** | 无直接关联内容间的切换 |
| **Fade** | 元素的出现与消失 |

---

## 8. 图标

M3 使用 **Material Symbols** 图标系统，提供以下特性：

- **三种风格**：Outlined（轮廓）、Rounded（圆角）、Sharp（锐角）
- **可变字体（Variable Font）**：支持 Weight（100–700）、Fill（0–1）、Grade（-25–200）、Optical Size（20–48）四个轴向调节
- **尺寸规范**：标准触摸目标 48dp × 48dp，图标视觉尺寸通常为 24dp

### 图标使用原则

- 与文字配合使用时，图标增强意义而非替代文字
- 交互性图标必须提供无障碍标签（aria-label / content description）
- 保持整个产品图标风格的一致性

---

## 9. 组件库

M3 提供超过 30 个 UI 组件，以下为主要组件分类概览：

### 9.1 操作类（Action）

| 组件 | 说明 |
|---|---|
| **Button（按钮）** | 五种变体：Filled、Filled Tonal、Elevated、Outlined、Text |
| **FAB（浮动操作按钮）** | 小型、标准、大型、扩展型，用于最高优先级操作 |
| **Icon Button（图标按钮）** | 仅图标的紧凑操作按钮 |
| **Segmented Button（分段按钮）** | 互斥或多选的选项组 |

#### 按钮强调层级

```
Filled Button        ← 最高强调（主要操作）
Filled Tonal Button  ← 次高强调（辅助操作）
Elevated Button      ← 中等强调（低对比表面上的操作）
Outlined Button      ← 中等强调（次要操作）
Text Button          ← 最低强调（内嵌操作）
```

### 9.2 通知类（Communication）

| 组件 | 说明 |
|---|---|
| **Badge（徽章）** | 数字或状态指示器，叠加在图标或头像上 |
| **Progress Indicator（进度指示器）** | 线性或环形，显示加载/操作进度 |
| **Snackbar（消息条）** | 短暂提示，可含一个操作按钮 |
| **Tooltip（工具提示）** | 悬停或长按时显示的简短说明 |

### 9.3 容器类（Containment）

| 组件 | 说明 |
|---|---|
| **Card（卡片）** | 三种变体：Elevated、Filled、Outlined，展示单一主题的内容 |
| **Dialog（对话框）** | 基础对话框和全屏对话框 |
| **Divider（分隔线）** | 水平或垂直内容分隔 |
| **Bottom Sheet（底部抽屉）** | 模态或持久化的补充内容区域 |

### 9.4 导航类（Navigation）

| 组件 | 适用场景 |
|---|---|
| **Navigation Bar** | Compact 设备，3–5 个目的地 |
| **Navigation Rail** | Medium 设备，3–7 个目的地 + 可选 FAB |
| **Navigation Drawer** | Expanded 设备，多目的地 |
| **Tab（选项卡）** | 同层级内容切换，主选项卡和次级选项卡 |
| **Top App Bar（顶部应用栏）** | 四种尺寸：Small、Center-aligned、Medium、Large |

### 9.5 选择类（Selection）

| 组件 | 说明 |
|---|---|
| **Checkbox（复选框）** | 多选项选择 |
| **Radio Button（单选按钮）** | 单选项选择 |
| **Switch（开关）** | 二值状态切换 |
| **Slider（滑块）** | 连续或离散值范围选择 |
| **Chip（芯片）** | 四种类型：Assist、Filter、Input、Suggestion |

### 9.6 输入类（Text Input）

| 组件 | 说明 |
|---|---|
| **Text Field（文本框）** | 两种变体：Filled 和 Outlined |
| **Search（搜索）** | 全宽搜索栏或搜索视图 |
| **Date Picker（日期选择器）** | 日历或输入模式 |
| **Time Picker（时间选择器）** | 时钟盘或键盘输入 |

---

## 10. 无障碍设计

无障碍设计在 M3 中是内建能力，而非事后补充：

### 10.1 颜色对比度

- 正常文字与背景对比度：**≥ 4.5:1**（WCAG AA 标准）
- 大号文字（18px+ 或加粗 14px+）：**≥ 3:1**
- 非文字 UI 元素：**≥ 3:1**
- M3 颜色角色配对默认满足最低 3:1 对比度要求

### 10.2 触摸目标

- 所有交互组件的最小触摸目标：**48dp × 48dp**
- 相邻触摸目标间距：**≥ 8dp**

### 10.3 字体缩放

- 支持系统字体大小缩放（最大 200%）
- 布局应在字体放大时保持可用性，避免文字截断

### 10.4 焦点管理

- 键盘/方向键导航顺序应与视觉阅读顺序一致
- 焦点状态需有清晰的视觉指示器

### 10.5 语义化标签

- 图标按钮必须提供文字说明
- 图片需有 alt 文字
- 组件状态（选中、禁用、展开）需通过无障碍 API 暴露

---

## 11. 设计令牌

### 11.1 概念

设计令牌（Design Tokens）是设计系统视觉风格的最小单元，用自解释的语义名称替代硬编码值：

```
// 不推荐
color: #6750A4;

// 推荐（使用设计令牌）
color: var(--md-sys-color-primary);
```

### 11.2 令牌层级

M3 采用三层令牌架构：

```
参考令牌（Reference Tokens）
  └─ 原始值，如调色板中的具体色调
      例：--md-ref-palette-primary40: #6750A4

系统令牌（System Tokens）
  └─ 语义化角色，映射参考令牌
      例：--md-sys-color-primary: var(--md-ref-palette-primary40)

组件令牌（Component Tokens）
  └─ 组件级别的具体使用
      例：--md-comp-filled-button-container-color: var(--md-sys-color-primary)
```

### 11.3 令牌分类

| 令牌类别 | 命名前缀 | 示例 |
|---|---|---|
| 颜色 | `--md-sys-color-` | `--md-sys-color-primary` |
| 排版 | `--md-sys-typescale-` | `--md-sys-typescale-body-large-size` |
| 形状 | `--md-sys-shape-` | `--md-sys-shape-corner-medium` |
| 状态 | `--md-sys-state-` | `--md-sys-state-hover-state-layer-opacity` |

### 11.4 工具支持

- **Material Theme Builder**：在线工具，根据品牌色生成完整 M3 配色方案并导出令牌
- **Figma Material 3 Design Kit**：包含完整组件、颜色样式和版式，与最新规范同步
- **Material Web / Jetpack Compose**：官方实现，直接使用 M3 令牌系统

---

## 参考资源

| 资源 | 链接 |
|---|---|
| M3 官方网站 | [m3.material.io](https://m3.material.io/) |
| M3 组件库 | [m3.material.io/components](https://m3.material.io/components) |
| M3 颜色角色 | [m3.material.io/styles/color/roles](https://m3.material.io/styles/color/roles) |
| M3 排版规范 | [m3.material.io/styles/typography](https://m3.material.io/styles/typography/applying-type) |
| M3 形状规范 | [m3.material.io/styles/shape](https://m3.material.io/styles/shape) |
| M3 布局规范 | [m3.material.io/foundations/layout](https://m3.material.io/foundations/layout/applying-layout) |
| M3 内容风格指南 | [m3.material.io/foundations/content-design](https://m3.material.io/foundations/content-design/style-guide) |
| Material Theme Builder | [m3.material.io/theme-builder](https://m3.material.io/theme-builder) |
| M3 Figma 设计套件 | [Figma Community](https://www.figma.com/community/file/1035203688168086460/material-3-design-kit) |
| Android Jetpack Compose M3 | [developer.android.com](https://developer.android.com/develop/ui/compose/designsystems/material3) |
