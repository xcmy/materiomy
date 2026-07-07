# Materio 设计体系（可移植清单）

> 目的：把本项目的**视觉样式 / 设计 token** 抽出来,搬到另一个项目复用。
> 本文档只关心**样式**,不涉及业务/数据逻辑。
> 技术栈：Vue 3 + Vuetify 3.4 + SCSS。主题色 `#8C57FF`(紫),字体 **Inter**。

---

## 0. 一句话结论

样式**不在 875 个组件里**,而集中在 5 处。要移植样式,拷下面这 5 处 + 按「§7 接入步骤」接线即可:

| 源 | 路径 | 内容 |
|---|---|---|
| ① SCSS 引擎 | `src/@core/scss/` | 变量 / mixin / 工具类 / 组件样式 / 布局 / 暗色 / 皮肤 / 第三方库覆盖(~4900 行) |
| ② 布局样式 | `src/@layouts/styles/` | 布局变量、全局、classes、RTL(~168 行) |
| ③ 覆盖入口 | `src/assets/styles/` | `styles.scss` + 变量覆盖入口(你写自定义的地方) |
| ④ 主题色板 | `src/plugins/vuetify/theme.ts` | **颜色 token**(亮/暗) |
| ⑤ 组件默认 | `src/plugins/vuetify/defaults.ts` | **Vuetify 组件全局默认**(variant/density/color…) |

外加 `themeConfig.ts`(应用级:默认皮肤、布局模式)。

---

## 1. 颜色 Token（来自 `theme.ts`）

主题色定义在 TS 里,运行时注入为 CSS 变量 `--v-theme-<name>`。

### 1.1 语义色（亮 / 暗 通用）

| Token | 值 | on-* 文字色 |
|---|---|---|
| primary | `#8C57FF` | `#fff` |
| primary-darken-1 | `#7E4EE6` | — |
| secondary | `#8A8D93` | `#fff` |
| success | `#56CA00` | `#fff` |
| info | `#16B1FF` | `#fff` |
| warning | `#FFB400` | `#fff` |
| error | `#FF4C51` | `#fff` |

> 6 个主题色名(primary/secondary/error/info/success/warning)在 `@core/scss/base/_variables.scss` 的 `$theme-colors-name` 里登记,用于生成对应工具类。

### 1.2 表面 / 背景色

| Token | 亮色 | 暗色 |
|---|---|---|
| background | `#f4f5fa` | `#28243D` |
| on-background | `#2E263D` | `#E7E3FC` |
| surface | `#fff` | `#312d4b` |
| on-surface | `#2E263D` | `#E7E3FC` |

### 1.3 灰阶 grey-50 → grey-900

| | 50 | 100 | 200 | 300 | 400 | 500 | 600 | 700 | 800 | 900 |
|---|---|---|---|---|---|---|---|---|---|---|
| 亮 | `#FAFAFA` | `#F5F5F5` | `#EEEEEE` | `#E0E0E0` | `#BDBDBD` | `#9E9E9E` | `#757575` | `#616161` | `#424242` | `#212121` |
| 暗 | `#2A2E42` | `#2F3349` | `#4A5072` | `#5E6692` | `#7983BB` | `#8692D0` | `#AAB3DE` | `#B6BEE3` | `#CFD3EC` | `#E7E9F6` |

### 1.4 专用色

| Token | 亮色 | 暗色 | 用途 |
|---|---|---|---|
| perfect-scrollbar-thumb | `#dbdade` | `#4a5072` | 滚动条 |
| skin-bordered-background/surface | `#fff` | `#312d4b` | bordered 皮肤 |
| expansion-panel-text-custom-bg | `#fafafa` | `#373350` | 折叠面板 |
| track-bg | `#F0F2F8` | `#474360` | 轨道背景 |
| chat-bg | `#F7F6FA` | `#373452` | 聊天背景 |
| table-header-color | `#F6F7FB` | `#3D3759` | 表头 |
| code-color | `#d400ff` | `#d400ff` | 代码 |
| tooltip-background | `#1A0E33` | `#F7F4FF` | tooltip |
| border-color | `#2E263D` | `#E7E3FC` | 边框基色 |

---

## 2. 语义变量（透明度 / 状态，来自 `theme.ts` `variables`）

> Vuetify 用这些 opacity 叠加在文字/状态上,是「质感」的关键。

| 变量 | 值 | 含义 |
|---|---|---|
| high-emphasis-opacity | `0.9` | 高强调文字 |
| medium-emphasis-opacity | `0.7` | 次要文字 |
| disabled-opacity | `0.4` | 禁用 |
| border-opacity | `0.12` | 边框 |
| hover-opacity | `0.04` | 悬停叠加 |
| focus-opacity | `0.1` | 聚焦 |
| selected-opacity | `0.08` | 选中 |
| activated-opacity | `0.16` | 激活 |
| pressed-opacity | `0.14` | 按下 |
| dragged-opacity | `0.1` | 拖拽 |
| overlay-scrim-opacity | `0.5` | 遮罩 |

---

## 3. 阴影 / 海拔（来自 `theme.ts` + `vuetify/_variables.scss`）

阴影是**单层 umbra**(penumbra/ambient 全部 transparent),靠 `--v-shadow-key-umbra-color` 着色:

- 亮色阴影基色：`#2E263D`；暗色：`#131120`
- 不同海拔的不透明度由 `--v-shadow-{xs,sm,md,lg,xl}-opacity` 控制(亮 0.16→0.24,暗 0.20→0.28)

海拔 0–24 的 box-shadow 在 `@core/scss/template/libs/vuetify/_variables.scss` 的 `$shadow-key-umbra` map 里(例:`elevation-2 = 0 2px 4px 0 rgba(基色, --v-shadow-xs-opacity)`)。

---

## 4. 排版（来自 `vuetify/_variables.scss`）

**字体族**：`Inter, sans-serif, -apple-system, "Segoe UI", roboto, …`(需在新项目引入 Inter 字体)

### 4.1 字体排印 scale（`$typography`)

| 级别 | size | weight | line-height | letter-spacing |
|---|---|---|---|---|
| h1 | 2.875rem | 500 | 4.25rem | normal |
| h2 | 2.375rem | 500 | 3.5rem | normal |
| h3 | 1.75rem | 500 | 2.625rem | normal |
| h4 | 1.5rem | 500 | 2.375rem | normal |
| h5 | 1.125rem | 500 | 1.75rem | normal |
| h6 | 0.9375rem | (默认) | 1.375rem | normal |
| subtitle-1 | 0.9375rem | — | 1.375rem | normal |
| subtitle-2 | 0.8125rem | — | 1.25rem | normal |
| body-1 | 0.9375rem | — | 1.375rem | normal |
| body-2 | 0.8125rem | — | 1.25rem | normal |
| caption | 0.8125rem | — | 1.125rem | 0.025rem |
| overline | — | 400 | 0.875rem | 0.05rem |
| button | 0.9375rem | 500 | — | normal · `text-transform: capitalize` |

> 基础字号 `base = 0.9375rem (15px)`,`sm = 0.8125rem (13px)`(见 `template/_variables.scss` 的 `$font-sizes`)。

### 4.2 工具类字号 scale（`$font-sizes`,`template/_variables.scss`)

`xs .75rem · sm .875rem · base 1rem · lg 1.125rem · xl 1.25rem · 2xl 1.5rem · 3xl 1.875rem · 4xl 2.25rem · 5xl 3rem · 6xl 3.75rem · 7xl 4.5rem · 8xl 6rem · 9xl 8rem`

对应 line-height map `$font-line-height` 同文件。

---

## 5. 间距 / 圆角 / 尺寸

### 5.1 圆角（`vuetify/_variables.scss`)
- 根圆角 `$border-radius-root: 6px`
- `$rounded`: `sm 4px` · `lg 8px` · `shaped 25px 0`

### 5.2 Gap 工具类 scale（`$gap`,`template/_variables.scss`)
`0=0 · 1=.25rem · 2=.5rem · 3=.75rem · 4=1rem · 5=1.25rem · 6=1.5rem … 12=3rem … 96=24rem`（4px 步进的 Tailwind 风格)

### 5.3 关键组件尺寸 token（`vuetify/_variables.scss` 节选)

| 组件 | token | 值 |
|---|---|---|
| Button | height / line-height | `38px` / `1.375rem`；disabled-opacity `.45` |
| Button | elevation | default 2 / hover 2 / active 0 |
| Card | title-font-size / line-height | `1.125rem` / `1.75rem`；text `0.9375rem`/`1.375rem` |
| Card | actions-padding | `0 6px 6px` |
| Chip | font-size / weight | `13px` / `500`；close `20px` |
| Field/Input | font-size / outline-opacity | `15px` / `0.22` |
| Dialog | elevation / header-padding | `10` / `20px` |
| Table | row-height / font-size | `50px` / `15px`；column-padding `0 20px` |
| Tabs | height / min-width | `38px` / `60px` |
| List item | min-height / padding | `38px` / `8px 20px` |
| Tooltip | radius / font / padding | `0.25rem` / `0.8125rem` / `4px 12px` |
| Badge | radius / height | `50px` / `1.375rem` |
| Expansion Panel | title-padding / min-height | `12px 20px` / `46px` |

---

## 6. 布局尺寸（`@layouts/styles/_variables.scss` + `@core` 覆盖）

| 项 | 值 |
|---|---|
| 垂直导航宽度 | `260px`(折叠 `68px`,`@core` 覆盖) |
| 顶栏高度 navbar | `64px` |
| 水平导航高度 | `64px` |
| Boxed 内容最大宽 | `1440px` |
| Footer 高度 | `56px`(`@core` 覆盖为 `54px`) |
| navbar/footer 圆角 | `10px` |
| 启用 RTL | `true` |
| z-index | 垂直导航 `1003` / overlay `1002`(`@core` 覆盖) |

---

## 7. Vuetify 组件全局默认（`defaults.ts`）

新项目 `createVuetify({ defaults })` 直接传入即可获得一致观感。要点:

- **输入类全部** `variant: 'outlined'` + `density: 'comfortable'` + `color: 'primary'` + `hideDetails: 'auto'`：`VTextField` `VSelect` `VAutocomplete` `VCombobox` `VFileInput` `VTextarea`
- `VBtn` / `VBadge` / `VTabs` / `VCheckbox` / `VRadioGroup` / `VSwitch` / `VSlider` / `VProgress*` 默认 `color: primary`
- `VBtn` 别名 `IconBtn`(= 图标按钮:`icon + variant:text + color:default`)
- `VSwitch` 默认 `inset: true`
- `VPagination` 默认 `variant: 'tonal'` + `comfortable` + 显示首尾页
- `VTooltip` 默认 `location: 'top'`；`VMenu` 默认 `offset: '2px'`
- `VRating` 默认激活色 `warning`
- `VSlider`/`VRangeSlider`：`trackSize 6`、`thumbSize 22`、`elevation 4`

---

## 8. 接入新项目（移植步骤）

### 前置
新项目需为 **Vue 3 + Vuetify 3.4 + SCSS(sass)**。引入 **Inter** 字体(`roboto-fontface`/`@fontsource/inter` 或 webfontloader)。

### 拷贝
把这些目录/文件整段拷到新项目对应位置:
```
src/@core/scss/         ← SCSS 引擎(必须)
src/@layouts/styles/    ← 布局样式(必须)
src/assets/styles/      ← 覆盖入口
src/plugins/vuetify/theme.ts      ← 颜色
src/plugins/vuetify/defaults.ts   ← 组件默认
themeConfig.ts          ← 可选(应用级配置,依赖 @core/@layouts)
```
> 注意 `@core/@layouts/@styles/@images` 是路径别名,需在 `vite.config.ts` + `tsconfig.json` 里配同名 alias(见本项目两文件)。

### 接线（两处 import）
1. **入口 `main.ts`**（顺序重要,先引擎后覆盖):
   ```ts
   import '@core/scss/template/index.scss'  // SCSS 引擎(base+布局+组件+工具类+皮肤)
   import '@styles/styles.scss'             // 你的覆盖入口
   ```
2. **Vuetify 插件 `plugins/vuetify/index.ts`**:
   ```ts
   import defaults from './defaults'
   import { themes } from './theme'
   import '@core/scss/template/libs/vuetify/index.scss'  // 组件视觉覆盖
   import 'vuetify/styles'
   createVuetify({ defaults, theme: { themes }, /* … */ })
   ```

### 自定义（不改 `@core` 源)
- 改**颜色**：编辑 `theme.ts`。
- 改**排版/圆距/组件尺寸**：在 `assets/styles/variables/_vuetify.scss` 里用 `@forward "...vuetify/variables" with (...)` 覆盖。
- 改**字号/间距/导航变量**：在 `assets/styles/variables/_template.scss` 里同法覆盖。
- 改**组件默认行为**：编辑 `defaults.ts`。

---

## 9. SCSS 变量覆盖链（自定义时的优先级）

```
@layouts/styles/variables           (布局基准)
   ↑ @forward with(...)
@core/scss/base/variables           (font-sizes / gaps / 导航 基准值)
   ↑ @forward with(...)
@core/scss/template/variables       (模板层覆盖)
   ↑ 用户
assets/styles/variables/_template.scss   ← 你在这里改

Vuetify SCSS 变量:
@core/scss/base/libs/vuetify/variables
   ↑ @forward with(...)
@core/scss/template/libs/vuetify/variables  (排版/圆角/阴影/组件尺寸)
   ↑ 用户
assets/styles/variables/_vuetify.scss    ← 你在这里改
```
越靠下优先级越高。**自定义只动最下面两个用户文件,别改 `@core` 源**,方便后续升级模板。
