# DESIGN.md — Figma Tokens Generator

> W3C DTCG 设计令牌编辑器的视觉与交互规范。以工具本身的令牌体系为唯一事实源（Dogfooding），追求精确、克制、黑白灰为主体与单一强调色的工程质感。

---

## 1. Visual Theme & Aesthetic Direction

- **定位**：纯前端、无构建依赖的 W3C Design Tokens Community Group (DTCG) 编辑器。
- **气质**：「白纸黑墨、单点提亮」。界面退居幕后，让颜色色块、数值排版和 DTCG JSON 结构成为视觉主角。
- **层级手段**：优先通过字重、间距、1px 细线与极轻的灰阶底色区分层级；不在扁平工作区面板上堆叠阴影或玻璃拟态。
- **信息克制**：去掉重复的辅助说明文案、装饰性状态圆点和重复图标按钮，让网格对齐、列头标签与组件状态自己说话。

---

## 2. Color Palette & Semantic Rules

### 2.1 Core Tokens（与 `DEFAULT_TOKENS` 严格一致）

| Token | CSS Variable | Hex | Role |
| :--- | :--- | :--- | :--- |
| `color.bg` | `--color-bg` | `#FFFFFF` | 主画布、顶部栏、卡片与输入焦点背景 |
| `color.bg-sub` | `--color-bg-sub` | `#F4F4F2` | 表头、预览栏头部、弹窗底部、次要填充面 |
| `color.text` | `--color-text` | `#111111` | 主标题、正文、键名、激活标签下划线、深色按钮 |
| `color.text-sub` | `--color-text-sub` | `#6B6B6B` | 列头、元数据、图标按钮默认态、次要文字 |
| `color.line` | `--color-line` | `#E5E5E0` | 1px 分隔线、面板边框、行分隔线 |
| `color.accent` | `--color-accent` | `#FF4D00` | 唯一强调色（严格遵循 Accent Budget） |
| `color.disabled` | `--color-disabled` | `#C9C9C4` | 禁用文本/边框/占位符与不可用控件状态 |

### 2.2 Derived Functional Tokens（派生交互与语义色）

| CSS Variable | Value | Usage |
| :--- | :--- | :--- |
| `--color-bg-hover` | `#F8F8F6` | 表格行、幽灵按钮与列表项悬停底色 |
| `--color-code-bg` | `#FAFAF8` | JSON 预览区与导入代码文本框画布 |
| `--color-line-strong` | `#C9C9C4` | 控件悬停边框与聚焦前边界（与 `color.disabled` 同阶） |
| `--color-accent-hover` | `#E04300` | 主强调按钮悬停态 |
| `--color-accent-ink` | `#CC3B00` | JSON `$type` / `$value` 关键字文字（浅底对比度 ≥ 5.2:1，符合 WCAG AA） |
| `--color-accent-soft` | `#FFF3ED` | 新增行瞬时高亮闪动与文件拖拽悬停底色 |
| `--color-danger` | `#C62828` | 非法 Hex / 非法数值校验错误描边与文本 |
| `--color-danger-soft` | `#FDF2F2` | 校验错误行底色与危险图标悬停底色 |
| `--color-warn-ink` | `#9A5B00` | 空名称、重复路径、路径冲突提示文本 |
| `--color-warn-bg` | `#FFF8EB` | 警告行与预览区顶部警告条底色 |
| `--color-warn-border` | `#EBD0A4` | 警告条边框 |
| `--color-ok-ink` | `#1B5E3F` | 导入解析成功提示文本（JSON / DESIGN.md / HTML / CSS） |

### 2.3 Accent Budget（强调色配额）

活力橙 `#FF4D00` **仅允许**出现在以下 4 处：

1. **主操作 CTA**：顶部栏 `Copy JSON`（`复制 JSON`）、导入弹窗 `Confirm import`（`确认导入`）与网页提取弹窗 `Extract tokens`（`提取令牌`）（同一视图同时最多一个主 CTA）。
2. **键盘焦点环**：`:focus-visible` 的 `2px solid var(--color-accent)` 轮廓。
3. **品牌标识**：左上角 24×24 图形标右下角单个方块。
4. **拖拽激活态**：导入区 `.dropzone.is-dragover` 的边框提示。

> 禁止将 `#FF4D00` 用于装饰圆点、筛选计数数字、表头、常规图标或批量边框。

---

## 3. Typography

### 3.1 Font Families

- **UI / Sans**：`"Inter", "Noto Sans JP", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`（通过 Google Fonts 按 `display=swap` 加载 `Inter` 400–700 与 `Noto Sans JP` 400–700，本地系统字体无缝回退）。
- **Code / Mono**：`ui-monospace, "SFMono-Regular", "JetBrains Mono", Menlo, Monaco, Consolas, monospace`

### 3.2 Type Scale（对齐项目 `font.size-*` 令牌）

| Role | Size | Weight | Line Height | Tracking | Font & Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Dialog Heading (`h1` inside `<dialog>`) | `20px` (`1.25rem`, `size-logo`) | `600` | `1.3` | `-0.02em` | Sans |
| Brand Title (`h1`) | `15px` (`0.9375rem`, `size-button`) | `600` | `1.2` | `-0.02em` | Sans；同级附 `12px` Mono `W3C DTCG` 弱标签（无胶囊框） |
| Control / Button / Body | `14px` (`0.875rem`, `size-body`) | `400` / `500` | `1.5` | `0` | Sans；按钮统一 `500`（主 CTA `600`） |
| Code / Token Input / JSON | `13px` (`0.8125rem`) | `400` / `500` | `1.55` | `0` | Mono；数字启用 `font-variant-numeric: tabular-nums` |
| Table Header / Meta / Feedback / Tag | `12px` (`0.75rem`, `size-small`) | `400` / `600` | `1.4` | `0.02em` | Sans / Mono；筛选计数与行号强制 `tabular-nums` |

### 3.3 Line-Height & Letter-Spacing Tokens（DTCG 与 Figma 兼容说明）

| Token | DTCG `$type` | Default | Role |
| :--- | :--- | :--- | :--- |
| `font.line-height-title` | `number` | `1.3` | 标题、品牌名、按钮、徽标与次标题的无单位行高倍数 |
| `font.line-height-body` | `number` | `1.8` | 正文、卡片描述、小字标注与页脚的无单位行高倍数 |
| `font.letter-spacing-title` | `string` | `0em` | 标题、品牌名与次标题字距（`em` 字符串） |
| `font.letter-spacing-body` | `string` | `0.02em` | 正文、卡片描述、输入框与页脚字距（`em` 字符串） |
| `font.letter-spacing-label` | `string` | `0.12em` | 标签/eyebrow、导航项、按钮、徽标与小字标注字距（`em` 字符串） |

> **为什么选择 `number` + `string`（`em`）**：W3C DTCG 2025.10 规范中 `dimension` 类型仅允许 `px` 与 `rem` 单位，不支持无单位行高倍数或 `em` 字距。将行高建模为无单位 `number` 可直接映射 Figma Float 变量与 Tokens Studio `lineHeights`；将字距建模为带 `em` 单位的 `string` 严格符合 DTCG 规范，并在 Tokens Studio / Figma 导入时可无损换算为百分比字距，同时在导入外部文件时也兼容 `$type: "lineHeight"` / `"letterSpacing"`。

---

## 4. Spacing & Layout Grid

### 4.1 Spacing Scale（严格 4px 基数，对齐 `DEFAULT_TOKENS`）

仅使用项目既有间距阶梯：`4px`、`8px`、`12px`、`16px`、`24px`、`32px`、`40px`、`56px`、`80px`。

```css
--space-4: 4px;
--space-8: 8px;
--space-12: 12px;
--space-16: 16px;
--space-24: 24px;
--space-32: 32px;
--space-40: 40px;
--space-56: 56px;
--space-80: 80px;
```

### 4.2 Layout Structure

- **顶部栏（`.app-header`）**：`position: sticky; top: 0;` 实色 `#FFFFFF`（无 `backdrop-filter`），最小高度 `52px`，内边距 `8px 24px`，底部 `1px solid #E5E5E0`。
- **主工作区（`.workspace`）**：居中 `max-width: 1600px`，内边距 `16px 24px 32px`，双栏网格 `minmax(0, 1.35fr) minmax(380px, 0.95fr)`，栏间距 `24px`。
- **表格对齐（Optical Alignment）**：列头单元格与输入文字均保持 `8px` 左内缩（`padding-left: 8px`），消除表头文字与行内输入框文字的 8–9px 错位。
- **右侧预览面板（`.preview-pane`）**：桌面端吸顶固定，高度 `calc(100dvh - var(--header-h) - 32px)`，最小高度 `440px`。

---

## 5. Radius, Borders & Elevation

| Token | Value | Usage |
| :--- | :--- | :--- |
| `--radius-default` | `4px` | 所有 UI 面板、按钮、输入框、下拉框、弹窗、拖拽区、Toast |
| `--radius-image` | `8px` | 预留给媒体/图片容器，不用于常规工具 UI 面板 |
| `--radius-inset` | `2px` | 嵌套极小视觉元素（品牌标内部 4 格、JSON 行内色块、分段开关滑块） |

- **Elevation**：主界面完全扁平（无 `--shadow-sm`），靠 `1px solid #E5E5E0` 区分边界。仅顶层浮层（`<dialog>`、`.toast`）使用 `--shadow-lg: 0 16px 40px rgba(17, 17, 17, 0.14), 0 2px 8px rgba(17, 17, 17, 0.06)`。

---

## 6. Component Specifications & State Matrix

| Component | Default | Hover | Focus / Focus-Visible | Active | Disabled | Invalid / Warning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Accent Button** (`Copy JSON` / `复制 JSON`, `Confirm import` / `确认导入`, `Extract tokens` / `提取令牌`) | `#FF4D00` 底、`#FFFFFF` 字、4px 圆角 | `#E04300` 底 | `2px solid #FF4D00`、`outline-offset: 2px` | `translateY(0.5px)` | `#F4F4F2` 底、`#C9C9C4` 字、`#E5E5E0` 边、`not-allowed` | — |
| **Dark Button** (`Add token` / `新增令牌`) | `#111111` 底、`#FFFFFF` 字 | `#2B2B2B` 底 | `2px solid #FF4D00`、`outline-offset: 2px` | `translateY(0.5px)` | `#F4F4F2` 底、`#C9C9C4` 字、`#E5E5E0` 边 | — |
| **Secondary Button** (`Extract from URL`, `Import`, `Download .json`, `Download DESIGN.md`) | `#FFFFFF` 底、`#111111` 字、`#E5E5E0` 边 | `#F4F4F2` 底、`#C9C9C4` 边 | `2px solid #FF4D00`、`outline-offset: 2px` | `translateY(0.5px)` | `#FFFFFF` 底、`#C9C9C4` 字、`#E5E5E0` 边 | — |
| **Ghost Button** (`Reset defaults`, `Add row`) | 透明底、`#6B6B6B` 字 | `#F4F4F2` 底、`#111111` 字 | `2px solid #FF4D00`、`outline-offset: 2px` | 同 Hover | 透明底、`#C9C9C4` 字 | — |
| **Icon Button** (复制/删除行) | `32×32`（触控 `44×44`），行内静默 `opacity: 0.45` | 行 hover 恢复 `1`；删除 hover `#FDF2F2` 底 / `#C62828` 字 | `2px solid #FF4D00`、`outline-offset: 1px`、`opacity: 1` | 同 Hover | `#C9C9C4`、`not-allowed` | — |
| **Filter Tabs** (`All`, `color`…) | 无边框标签、`#6B6B6B` 字、Mono 计数 | `#F4F4F2` 极轻底、`#111111` 字 | `2px solid #FF4D00` | `aria-pressed="true"`：`#111111` 字 + 底部 `2px solid #111111` 下划线 | — | — |
| **Segmented Control** (`Pretty` / `Minified`, `EN / 中文`, 导入格式切换) | `#F4F4F2` 凹槽 + `#E5E5E0` 边 | 未选文字 `#111111` | `2px solid #FF4D00` | 选中项 `#FFFFFF` 底 + `1px #E5E5E0` 描边 + `#111111` 字 | `#C9C9C4` | — |
| **Token Row Input / Select** | **Ghost-at-rest**：透明底、透明边、`32px` 高、`8px` 左右内边距 | 行悬停露 `#E5E5E0` 边框；输入框悬停 `#C9C9C4` | `:focus` 为 `#FFFFFF` 底 + `#111111` 边；`:focus-visible` 加 `2px solid #FF4D00` | — | `#F4F4F2` 底、`#C9C9C4` 字 | 错误：`#C62828` 边 + `#FDF2F2` 底；警告：行底 `#FFF8EB` |
| **Color Swatch + Hex** | `28×28` 棋盘格底色块、`4px` 圆角、`inset 0 0 0 1px rgba(17,17,17,0.14)` 内描边确保 `#FFFFFF` 可见 | 边框 `#111111` | `:focus-within` `2px solid #FF4D00` | — | — | 非法 Hex 行内提示 + `aria-invalid="true"` |
| **Dimension Control** | 合并 `32px` 框（数值 + `px`/`rem` 单位），与普通输入同享 Ghost-at-rest 样式 | 边框 `#C9C9C4` | `:focus-within` `#111111` 边（键盘加橙环） | — | `#F4F4F2` 底 | 非法数值行内提示 + `aria-invalid="true"` |
| **JSON Preview Panel** | 单色克制高亮：键 `#111111`、`$type`/`$value` `#CC3B00`、字符串 `#4A4A46`、数值 `#111111`、布尔 `#6B6B6B`、标点 `#8C8C85`；左侧行号带 `1px` 竖线分隔 | 行微亮 `rgba(17,17,17,0.03)` | — | — | — | 顶部简洁警告条（SVG 图标 + 摘要） |
| **Inline Row Feedback** | 占满整行第二行（`grid-column: 1 / -1`），平时隐藏 | — | — | — | — | 左侧 `2px` 竖条区分 `error`（`#C62828`）与 `warning`（`#9A5B00`） |
| **Empty State** | 简洁单色图标 + 明确文案 + 恢复按钮（`Clear filters` / `Add token` / `Extract from URL` / `Import tokens` / `Reset defaults`） | — | — | — | — | — |
| **Import `<dialog>`** | 原生 `<dialog closedby="any">`，`4px` 圆角，无 `role="dialog"` 冗余属性 | — | `autofocus` 落入粘贴框；Esc / 背景点击关闭 | — | `Confirm import` 在无有效解析结果（JSON / DESIGN.md / HTML / CSS）时 `disabled` | 实时解析状态行（成功 `#1B5E3F` / 失败 `#C62828`） |
| **Toast** | 右下角 `#111111` 底、`#FFFFFF` 字、`4px` 圆角，支持 `Undo` / `撤销` | `Undo` 按钮悬停半透明白底 | `2px solid #FF4D00` | — | — | — |

---

## 7. Responsive, Accessibility & Motion

- **断点**：
  - `<= 1120px`：双栏切换为单栏堆叠，预览面板取消吸顶，提供折叠/展开按钮，展开态内容区最大高度 `460px`。
  - `<= 720px`：隐藏桌面表头，令牌行切换为双列网格 + 全宽值控件 + 底部操作栏，显示移动端精简标签；输入框字号 `>= 16px` 防止 iOS 自动缩放；预览面板输入框改为单列堆叠。
- **触控目标**：桌面端最小 `32px`，`@media (pointer: coarse)` 下按钮、输入框、图标按钮统一提升至 `min-height: 44px`（图标按钮 `44×44`）。
- **无障碍**：
  - 单一 `<h1>`（品牌标题）+ 语义地标（`<header>` / `<main>` / `<section aria-labelledby>` / `<aside>`）。
  - `<ul role="list">` 保证 Safari 列表语义。
  - 所有交互校验错误通过 `aria-invalid` 与动态 `aria-describedby` 关联行内错误提示，并通过页面唯一 `aria-live="polite"` 区域防抖播报。
  - 区分鼠标 `:focus` 与键盘 `:focus-visible`，避免点击输入时双重描边干扰。
- **动效**：过渡时长控制在 `120ms–160ms`；全局尊重 `@media (prefers-reduced-motion: reduce)`，关闭动画、过渡与平滑滚动。

---

## 8. Mini Webpage Specimen, Brand Presets & Token Mapping

- **面板结构**：右侧 `.preview-pane` 采用 WAI-ARIA `tablist` 双标签切换（`Component preview` / `组件预览` 默认激活、`DTCG JSON`），支持方向键（`←` / `→` / `Home` / `End`）切换。`Pretty / Minified`（`格式化 / 压缩`）开关仅在 `DTCG JSON` 标签激活时显示；`<= 1120px` 时显示折叠按钮。
- **Mini 页面 Specimen（`.pv-site`）**：完整模拟一个随令牌实时换装的微型页面，自上而下涵盖：顶部导航条（品牌名 / 导航项 / CTA）、Hero（徽标 / 主标题 / 副标题 / 主次禁用按钮）、徽标组与商品/内容卡片（含 `--pv-radius-image` 媒体区与价格行）、表单（默认/聚焦/禁用输入框、自适应下拉框、复选框与可交互开关）及页脚条；下方紧随主题自适应背景的**字阶卡片**、全量**色板**（点击复制 Hex）、**间距标尺**与**圆角示例**。导航条中品牌名区域使用 `flex: 0 1 auto; min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;` 单行省略截断，导航链接组（含每个链接项）与开始按钮固定 `flex: none; white-space: nowrap;`，品牌名再长也绝不把链接挤成竖排单字（完整品牌名保留在 DOM 与 `title` 提示中）。
- **品牌预设栏（`.preset-bar`）**：位于主工作区顶部全宽单行栏，内置 `Default`（`默认`）+ 12 个开源品牌预设（Nike、Apple、Linear、Vercel、Stripe、Notion、Airbnb、Spotify、Figma、Shopify、Starbucks、Saint Laurent），数据预置自 [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)（MIT），**不在运行时抓取外部网站**，仅作设计参考，品牌视觉归原品牌所有。来源署名下沉至页面底部静默 `.app-footer`，让 1440px 桌面端完整呈现全部 13 个品牌预设按钮且无横向裁切。
- **实时字体预览（Google Fonts）**：
  - `.pv-stage` 使用双变量隔离：`--pv-font-en`（绑定 `font.family-en`，用于导航、按钮、徽标、价格、页脚品牌与数字示例），`--pv-font-jp`（绑定 `font.family-jp`，用于标题、正文、卡片与表单）。若当前仅存在 1 个有效 `fontFamily` 令牌，则自动通用于全站预览。
  - 输入防抖 `400ms`（切换预设/导入/初始化时立即加载），动态注入 `https://fonts.googleapis.com/css2?family=...:wght@400;500;700&display=swap`，并使用 `fontLoadState` 缓存已加载/加载中/失败字体，避免重复请求。
  - 专有品牌字体（如 `sohne-var`、`SF Pro`、`Nike Futura ND`、`SpotifyMixUI`、`SoDoSans`、`Helvetica_Reg`）映射至最接近的 Google Fonts 开源替代字体，并在 `#pv-font-note` 角落诚实标注实际渲染字体名（如 `Rendered: Plus Jakarta Sans (substitute for sohne-var)` / `渲染字体：Plus Jakarta Sans（替代 sohne-var）`）。
  - 字体名经过白名单清洗防止 CSS/URL 注入；字体不存在或加载失败时移除 `<link>`、回退至系统字体栈并在 `#pv-font-note` 提示，不空白、不报错。字阶区 5 行右侧统一展示 `<渲染字体名> · <字号> / <行高> / <字距>`。
- **导入与导出（`DTCG JSON` / `DESIGN.md` / `HTML / CSS`）**：
  - 导入弹窗支持切换或自动识别 `DTCG JSON`、`DESIGN.md` 与 `HTML / CSS` 三种格式，支持将 `rgb()`/`rgba()` 转为 Hex 并尽力解析颜色、字体族、圆角、间距、字号、行高与字距，未匹配核心槽位回退默认值并在状态行提示。
  - 导出栏新增 **`Download DESIGN.md`**（`下载 DESIGN.md`，`buildDesignMdOutput()`），生成含 YAML frontmatter 与 Markdown 表格的规范文件，可直接回导本工具闭环编辑。
- **从网页提取（`#extract-dialog`）**：三条路径并行，统一遵循 **§11 提取算法**：
  1. **输入网址提取（后端 API，主推）**：调用顶层可配置常量 `EXTRACT_API = 'https://tokens.kevinx.cc/api/extract'`（`POST`，请求体 `{ url }`，15s 超时）。兼容 `{ tokens: [...], designMd: '...', source: { url, title } }` 与 `{ error: '...' }`；`tokens` 兼容扁平对象、DTCG `$type`/`$value` 与点号路径，缺失时自动回退解析 `designMd`。服务不可用/超时/报错时按当前界面语言（EN / 中文）给出清晰提示，并引导改用书签或一键切换 `Paste HTML / CSS`（`粘贴 HTML / CSS`）。
  2. **书签工具（本地只读采样）**：可拖入书签栏的零网络请求脚本，仅读取目标页计算样式与样式表自定义属性（背景、次背景、文字、次文字、描边、强调色、字体、字号、行高、字距、圆角、间距、阴影），内嵌与前端粘贴解析完全一致的 `extractPaletteAndTitle()` 算法，生成 `DESIGN.md` 复制到剪贴板，并以 UTF-8 Base64URL 经 `#extract=` hash 传入本工具自动载入预览（随后 `history.replaceState` 清理 hash）。
  3. **粘贴 HTML / CSS 源码**：直接复用 `#import-dialog` 的 `HTML / CSS` 模式，调用同一套 `extractPaletteAndTitle()` 解析样式与 `<title>`。
- **作用域隔离**：所有实时预览令牌均写入 `.pv-stage`（`#component-preview`）的 `--pv-*` 自定义属性，**绝不污染工具外壳的 `--color-*` / `--radius-*` 变量**。深色预设（如 Linear、Spotify）下仅 `.pv-site` 与 `.pv-type-card` 切换为深色，工具外壳保持白底黑墨克制风格。`.pv-stage` 内全部可聚焦元素屏蔽外壳橙色 `#FF4D00` 轮廓，统一使用单层 `--pv-accent` 边框与 `0 0 0 3px color-mix(in srgb, var(--pv-accent) 25%, transparent)` 柔和焦点环（与静态「聚焦」示例保持一致）。
- **语义映射与回退规则**（按完整路径 → 叶子名称别名 → 分组首项/默认值顺序容错）：

| 预览变量 | 优先匹配路径 | 叶子别名 | 约束范围 | 回退值 |
| :--- | :--- | :--- | :--- | :--- |
| `--pv-bg` | `color.bg`, `color.background` | `bg`, `background` | 合法 Hex | `#FFFFFF` |
| `--pv-bg-sub` | `color.bg-sub`, `color.surface`, `color.bg-secondary` | `bg-sub`, `surface` | 合法 Hex | `#F4F4F2` |
| `--pv-text` | `color.text`, `color.ink`, `color.foreground` | `text`, `foreground`, `ink` | 合法 Hex | `#111111` |
| `--pv-text-sub` | `color.text-sub`, `color.muted`, `color.text-secondary` | `text-sub`, `muted` | 合法 Hex | `#6B6B6B` |
| `--pv-line` | `color.line`, `color.border`, `color.divider` | `line`, `border` | 合法 Hex | `#E5E5E0` |
| `--pv-accent` | `color.accent`, `color.primary`, `brand.accent`, `brand.primary` | `accent`, `primary`, `brand` | 合法 Hex（前景自动按 WCAG 亮度选 `#111111` / `#FFFFFF`） | `#FF4D00` |
| `--pv-disabled` | `color.disabled` | `disabled` | 合法 Hex | `#C9C9C4` |
| `--pv-radius` | `radius.default`, `radius.md`, `radius.base`, `radius.sm` | `default`（或首个 `radius.*`） | `0–48px` | `4px` |
| `--pv-radius-image` | `radius.image`, `radius.lg`, `radius.card` | `image`, `card` | `0–48px` | `--pv-radius` / `8px` |
| `--pv-space-sm/md/lg` | `spacing.8/16/24`, `spacing.sm/md/lg` | `8/16/24`, `sm/md/lg` | `2–32` / `4–48` / `8–64px` | `8px` / `16px` / `24px` |
| `--pv-font-en` / `--pv-font-jp` | `font.family-en`, `font.family-jp` | `family-en`, `family-jp`, `sans`, `cjk` | 清洗非法字符；专有字体映射公开替代并注明 | `Inter` / `Noto Sans JP`（单字体时全站通用） |
| `--pv-font-logo` | `font.size-logo`, `font.size-brand`, `font.size-heading-md` | `size-logo`, `size-brand` | `12–32px` | `20px` |
| `--pv-font-title` | `font.size-product-name`, `font.size-title`, `font.size-heading`, `font.size-h1`, `font.size-logo` | `size-product-name`, `size-title`, `size-heading` | `12–56px` | `28px` |
| `--pv-font-price` | `font.size-price`, `font.size-subtitle`, `font.size-logo`, `font.size-h2` | `size-price`, `size-subtitle` | `12–40px` | `24px` |
| `--pv-font-subtitle` | `font.size-price`, `font.size-logo`, `font.size-subtitle`, `font.size-h2` | `size-price`, `size-logo`, `size-subtitle` | `12–40px` | `20px` |
| `--pv-font-body` | `font.size-body`, `font.size-base`, `font.size-text` | `size-body`, `size-base` | `10–28px` | `14px` |
| `--pv-font-small` | `font.size-small`, `font.size-caption`, `font.size-xs` | `size-small`, `size-caption` | `9–22px` | `12px` |
| `--pv-font-button` | `font.size-button`, `font.size-btn`, `font.size-body` | `size-button`, `size-btn` | `10–24px` | `15px` |
| `--pv-lh-title` | `font.line-height-title`, `font.line-height-heading` | `line-height-title`, `line-height-heading` | `0.8–3.0` 倍数 | `1.3` |
| `--pv-lh-body` | `font.line-height-body`, `font.line-height-base` | `line-height-body`, `line-height-base` | `0.8–3.0` 倍数 | `1.8` |
| `--pv-ls-title` | `font.letter-spacing-title`, `font.letter-spacing-heading` | `letter-spacing-title`, `letter-spacing-heading` | `-0.2–0.5em` / `-4–16px` | `0em` |
| `--pv-ls-body` | `font.letter-spacing-body`, `font.letter-spacing-base` | `letter-spacing-body`, `letter-spacing-base` | `-0.2–0.5em` / `-4–16px` | `0.02em` |
| `--pv-ls-label` | `font.letter-spacing-label`, `font.letter-spacing-eyebrow` | `letter-spacing-label`, `letter-spacing-eyebrow` | `-0.2–0.5em` / `-4–16px` | `0.12em` |

- **字阶行展示格式**：5 行右侧统一展示 `<渲染字体名> · <字号> / <行高> / <字距>`（如 `Noto Sans JP · 14px / 1.8 / 0.02em`），并在英文模式下保留一行日文示例 `日本語タイポグラフィ Aa` 以直观呈现 CJK 字体效果。
- **国际化（i18n）规则**：工具默认语言为 **English（`EN`）**，顶部栏右侧提供 `EN / 中文` 分段切换按钮，用户选择持久化至 `localStorage`（键名 `figma-tokens-generator:lang`）。切换时同步更新 `<html lang>`（`en` / `zh-CN`）、`document.title`、全部 UI 文案、导入/提取弹窗、提示报错、空状态、页脚署名以及 mini 页面 specimen 示例文案（英文版使用专业设计工具术语，如 `Extract from URL` / `Import` / `Download .json` / `Copy JSON` / `Brand presets` / `Component preview` / `Add token`）。
- **动态全量展示**：色板展示全部 `color` 令牌（点击复制 Hex，色值行瞬时反馈「已复制 / Copied」）；间距标尺与圆角示例分别展示全部 `spacing.*` 与 `radius.*` 的 `dimension`/`number` 令牌，按像素等价值升序排列。某类令牌清空时展示单行轻量空提示，不崩溃。

---

## 9. Do's and Don'ts

### Do
- **Do** 严格复用 `DEFAULT_TOKENS` 的颜色、4px 圆角与 4px 间距阶梯，让工具界面本身成为规范样板。
- **Do** 默认让表格单元格保持 Ghost-at-rest（静默无框），只在悬停与聚焦时显露编辑边界。
- **Do** 将校验错误精确标定到具体输入框与具体行，同时保持 JSON 预览区汇总可见。
- **Do** 对不可用操作（已处于默认状态时的 `重置示例`、无导出项时的 `复制`/`下载`、无有效解析时的 `确认导入`）显式设置 `disabled` 状态。
- **Do** 仅保留简洁的 DTCG 类型枚举（`color`、`dimension`、`fontFamily`、`number`、`string`）与紧凑工具栏。

### Don't
- **Don't** 在标题旁放置无语义的脉冲圆点或装饰性小圆点（`.live-dot`）。
- **Don't** 把表格渲染成 100+ 个带灰框的「表单盒子矩阵」。
- **Don't** 在表尾或工具栏堆砌冗长说明文字（如「支持用 `.` 分隔嵌套分组…实时同步至右侧 JSON」）。
- **Don't** 在顶部栏与预览区头部分别重复放置相同功能的复制/下载按钮。
- **Don't** 使用毛玻璃（`backdrop-filter`）、彩色边框发光、多色彩虹 JSON 高亮或圆角胶囊堆叠。
- **Don't** 在静默回退非法色值为 `#000000` 时不给用户任何错误提示。

---

## 10. Round 2 Designer Critique & Polish Log（Impeccable 方法）

| 维度 | 发现的问题 | 实际改动与设计理由 |
| :--- | :--- | :--- |
| **工作流与顶部栏层级** | 原先 `重置示例`（低频破坏性操作）与高频导入导出并排；新增 `从网页提取` 与 `下载 DESIGN.md` 后若全塞顶栏会拥挤。 | 顶栏按「输入（`从网页提取`、`导入`）\| 输出（`下载 .json`、`下载 DESIGN.md`、`复制 JSON` 橙色唯一主 CTA）」分组；将低频 `重置示例` 下沉至表格底部右侧，与 `添加一行` 首尾呼应。 |
| **预设栏裁切与重复操作** | 原先 `.preset-bar` 右侧同时放置 `下载预设 JSON` 与超长 MIT 署名，在 `1440px` 上把 `Shopify` / `Starbucks` / `Saint Laurent` 挤出可视区，且与顶栏下载按钮重复。 | 移除重复的 `下载预设 JSON`，将 MIT 署名与非背书声明下沉至底部静默 `.app-footer`，释放整行宽度让全部 13 个预设芯片一屏直达。 |
| **预览区壳层隔离** | 点击预览区「默认」输入框时出现外壳 `#FF4D00` 轮廓与预览紫框双层叠加，且视觉圆角感偏大。 | 在 `.pv-stage` 内屏蔽外壳全局 `:focus/:focus-visible` 轮廓，统一使用单层 `--pv-accent` 边框 + 25% 同色柔和光环，并与静态「聚焦」示例保持完全一致；输入框/下拉框圆角严格绑定 `--pv-radius`。 |
| **去说明化与真实文案** | `#pv-site` 内含 `W3C DTCG 2025.10` 徽标与「编辑左侧任意颜色…」等元说明文字，像说明书而非真实界面样张。 | 删除冗余徽标，将 Hero 与卡片替换为克制的真实产品文案（`精准构建界面语言`、`Modular UI Kit`），让字阶、对比与留白自己说话。 |
| **图标一致性与微反馈** | 不同位置 SVG 描边在 `2` / `2.2` 间混用；色板点击仅弹 toast，缺少就地确认反馈。 | 统一 14px UI 图标为 `stroke-width="1.75"`；为 `.pv-btn`、`.preset-chip`、`.pv-swatch` 增加克制 hover/active 反馈，点击色块后色值行瞬时切换「已复制」1.2s。 |
| **字体真实性与错误可读性** | 专有品牌字体若直接展示原名易误导；部分校验错误偏机械（如「Hex 色值无效（需为 #RGB 或 #RRGGBB）」）。 | 引入动态 Google Fonts 加载、`PROPRIETARY_FONT_MAP` 替代映射与 `#pv-font-note` 诚实标注，并在字阶区展示字体名；全部校验与 API 报错改为自然、可执行的中文指引。 |

---

## 11. 提取算法

> 前端书签工具（`buildBookmarkletBody()`）、粘贴 HTML/CSS 解析（`parseHtmlCss()`）共用同一纯函数 `extractPaletteAndTitle(signals)`；后端提取 API（`tokens.kevinx.cc/api/extract`，由 Muse 维护）须同步以下规则，保证三条路径输出一致。

### 11.1 颜色值解析

- **支持格式**：
  - Hex：`#RRGGBB`、`#RGB`、`#RRGGBBAA`、`#RGBA`（统一转为大写 `#RRGGBB`；带透明通道且 alpha byte `< 20` 视为透明并丢弃）。
  - 函数语法：`rgb(r, g, b)`、`rgba(r, g, b, a)`、`rgb(r g b)`、`rgb(r g b / a)`（alpha `< 0.08` 或 `< 8%` 视为透明并丢弃）。
  - CSS 变量裸 RGB 三元组：仅在解析非尺寸/字重类自定义属性时开启（如 Shopify 主题常见 `--color-button: 50,55,73` 或 `50 55 73`），各通道校验 `0..255`。
  - `var(--name[, fallback])` 展开：最多递归 3 层，支持 `rgb(var(--color-button))` 与 `rgba(var(--color-button), 0.9)` 写法。
- **作用域优先（CSS 变量收集）**：
  - 优先采用 `:root` / `html` / `body` / `.color-scheme-1` / light 主题声明。
  - 跳过 `@media (prefers-color-scheme: dark)`、`.dark`、`data-theme="dark"` 与次级配色方案（`.color-scheme-2` 及以上），防止暗色或次级区块覆盖主主题变量；其中次级配色方案的 `--color-background` 等背景变量仅补充到背景候选池 `bgColors` 以辅助推断 `bg-sub`。
  - 书签工具在遍历 `document.styleSheets`（容忍跨域 `try/catch`）之外，额外对 `document.body`、`[class*="color-scheme"]` 与 `document.documentElement` 调用 `getComputedStyle().getPropertyValue()` 探测核心语义变量，确保跨域样式表场景下仍可读取变量值。

### 11.2 优先级 1：CSS 自定义属性意图映射

在进入频率统计前，优先按以下顺序匹配已解析的自定义属性（精确名称优先，其次正则模式匹配，命中排除词则跳过）：

| 目标槽位 | 优先精确变量名（去 `--` 小写） | 模式回退与排除规则 | 额外约束 |
| :--- | :--- | :--- | :--- |
| `accent` | `color-button`, `color-primary`, `primary`, `accent`, `brand`, `color-accent`, `color-brand`, `color-cta`, `cta`, `button-bg`, `btn-bg`, `color-button-bg`, `color-base-accent-1` | 末尾匹配 `button\|primary\|accent\|brand\|cta`（可选 `-color/-bg/-rgb/-1`）；排除 `text/fg/foreground/on-/hover/active/disabled/secondary/muted/soft/light/shadow/outline/border/badge` | 仅拒绝与 `bg` 近重复（`Δ <= 3`）；**允许与 `text` 同色**（如黑白极简或深蓝按钮主题） |
| `bg` | `color-background`, `color-bg`, `background`, `bg`, `color-canvas`, `canvas`, `page-bg`, `bg-color`, `background-color`, `color-base-background-1` | 末尾匹配 `background\|bg\|canvas`；排除 `sub/secondary/alt/hover/muted/soft/card/badge/button/btn/overlay/input/dark/accent/danger/warn/text/fg/foreground/border/line/shadow` | — |
| `bg-sub` | `color-bg-sub`, `bg-sub`, `color-background-secondary`, `color-surface`, `surface`, `color-bg-secondary`, `bg-secondary`, `card-bg`, `color-card-bg`, `color-base-background-2`, `muted-bg`, `color-muted-bg`, `surface-1`, `surface-sub` | 末尾匹配 `bg-sub\|bg-secondary\|background-secondary\|background-2\|surface\|card-bg\|subtle-bg\|muted-bg`；排除 `text/fg/foreground/border/line/shadow/hover` | 只要与 `bg` 不同即可保留（即使 `Δ <= 3`） |
| `text` | `color-foreground`, `color-text`, `foreground`, `text`, `ink`, `color-ink`, `text-color`, `body-color`, `color-base-text`, `color-body` | 末尾匹配 `foreground\|text\|ink`；排除 `sub/secondary/muted/subtle/light/button/btn/badge/disabled/inverse/on-/hover/accent/link/placeholder/bg/background` | 拒绝与 `bg` 近重复（`Δ <= 3`） |
| `text-sub` | `color-text-sub`, `text-sub`, `color-text-secondary`, `text-secondary`, `color-muted`, `muted`, `color-foreground-muted`, `color-subtle`, `subtle`, `text-muted`, `ink-muted`, `color-secondary-text` | 末尾匹配 `text-sub\|text-secondary\|text-muted\|text-subtle\|muted-foreground\|foreground-muted\|ink-muted\|secondary-text`；排除 `bg/background/border/line/button/badge` | — |
| `line` | `color-line`, `line`, `color-border`, `border`, `border-color`, `color-divider`, `divider`, `hairline`, `color-hairline` | 末尾匹配 `line\|border\|divider\|hairline`；排除 `hover/focus/strong/active/accent/error/danger/button/radius/width` | — |
| `disabled` | `color-disabled`, `disabled`, `color-inactive`, `inactive`, `disabled-color`, `text-disabled` | 末尾匹配 `disabled\|inactive`；排除 `shadow/hover` | — |

### 11.3 优先级 2：频率 + 语义推断与回退链

当对应槽位未命中 CSS 自定义属性时，按以下规则从语义候选池推断（`lum` 为 sRGB 加权亮度 `0..1`，`chroma = max(R,G,B) - min(R,G,B)`，`0..255`）：

1. **`accent` 四级回退链（核心防角标误选）**：
   - **语义交互色收集（`actionColors`）**：分别累计按钮（`button`、`[role=button]`、`.btn`、`.button`、`.cta`、`input[type=submit]` 等背景色 → `btn`）与链接（`a` 背景/文字色 → `link`）。排除类名含 `badge/cart-count/bubble/pill/dot/alert/toast/notice/ribbon/flag/tag-new/notification` 或渲染尺寸 `< 28×28` 的微元素（但仍计入全局 `allColors` 以便统计总出现次数）。
   - **低频鲜艳色过滤**：任何 `chroma >= 40` 且合并后总出现次数 `<= 2` 的颜色，大概率为购物车角标/提示点缀，**禁止选作 `accent`**。
   - **优先级 2a（高频交互色）**：排除与 `bg` / `bg-sub` 近重复且剔除低频鲜艳色后，按 `btn * 3 + link * 1.5 + min(totalCount, 20) * 0.25 + (不与 text 近重复 ? 0.5 : 0)` 选最高分。
   - **优先级 2b（高频鲜艳色）**：从全局去重色池选首个 `chroma >= 40`、合并出现次数 `>= 3` 且不与 `bg` / `bg-sub` / `text` / `text-sub` / `line` 近重复的颜色。
   - **优先级 2c（中性兜底）**：若页面存在任意有效颜色且 `text` 与 `bg` 不近重复，则取 `text`；完全无颜色信号时回退 `#FF4D00`。
2. **其余槽位回退顺序**：
   - `bg`：`bodyBg` → 去重 `bgColors` 最高频 → 去重 `allColors` 最高频 → `#FFFFFF`。
   - `bg-sub`：受 `bg` 保护去重后的 `bgColors` 中 `hex !== bg`、`chroma < 45`、`Δlum < 0.30` 的最高频 → 原始未合并 `bgColors`/`allColors` 中 `hex !== bg`、`chroma < 40`、`Δlum < 0.25` → 浅底 `#F4F4F2` / 深底 `#181818`。
   - `text`：`bodyText`（须与 `bg` 不近重复）→ 去重 `textColors` 中 `Δlum >= 0.35` 的最高频 → 去重 `allColors` 中对比度最大且 `Δlum >= 0.35` → 浅底 `#111111` / 深底 `#F5F5F5`。
   - `text-sub`：去重 `textColors` 再 `allColors` 中不与 `bg`/`bg-sub`/`text` 近重复、`chroma < 45`、`Δlum >= 0.16` 的最高频 → 浅底 `#6B6B6B` / 深底 `#A0A0A0`。
   - `line`：去重 `lineColors` 中不与 `bg` 近重复（优先 `chroma < 45`）→ 去重 `allColors` 中 `chroma < 35` 且 `0.04 <= Δlum <= 0.25` → 浅底 `#E5E5E0` / 深底 `#2A2A2A`。
   - `disabled`：`text-sub` 与 `bg-sub` 的 RGB 线性中点色。

### 11.4 近重复颜色去重（`Δ <= 3`）

- **合并判定**：两颜色满足 `|R1 - R2| <= 3 && |G1 - G2| <= 3 && |B1 - B2| <= 3` 时视为近重复。
- **合并策略**：按原始出现频次降序（频次相同按 Hex 字典序稳定排序），将低频近重复色并入首个高频代表色并累加频次。
- **`bg` 与 `bg-sub` 保护例外**：对 `bgColors` 执行去重时显式传入 `protectedHex = bg`。任何与 `bg` 不同但 `Δ <= 3` 的浅背景（例如 `bg = #FFFFFF` 与 `bg-sub = #FCFCFC`）**禁止合并进 `bg`**，以保留主画布与次要表面的细微层级差别。

### 11.5 圆角提取

- **优先级 1（CSS 自定义属性意图）**：
  - 支持 `px`、`rem`/`em`（`×16`）、裸 `0`（如 `0` / `0px` / `0rem` / `0%` → `0`）、`var(--name[, fallback])` 展开（最多 3 层）及简单 `calc()` / `min()` / `max()` 运算（负数结果钳制为 `0`）。**`0` 是合法圆角值，严禁按 falsy 视为缺失**。
  - `radius.default` 优先精确变量：`--buttons-radius`、`--inputs-radius`、`--button-radius`、`--input-radius`、`--buttons-radius-outset`、`--inputs-radius-outset`、`--radius-default`、`--border-radius`、`--radius`、`--radius-md`、`--radius-base`、`--radius-sm`、`--popup-corner-radius`。
  - `radius.image` 优先精确变量：`--media-radius`、`--product-card-corner-radius`、`--collection-card-corner-radius`、`--card-corner-radius`、`--blog-card-corner-radius`、`--radius-image`、`--image-radius`、`--card-radius`、`--radius-card`、`--radius-lg`、`--popup-corner-radius`。
  - 排除含 `badge` / `pill` / `avatar` / `circle` / `full` / `dot` / `switch` / `toggle` / `border-width` / `opacity` / `shadow` / `offset` 的变量。
- **优先级 2（无变量时频率 + 语义推断）**：
  - 统计 `border-radius` 计算/声明值时必须**包含 `0` 与 `var()` 展开结果**。
  - 过滤胶囊与圆形：`>= 100px`（如 `999px`）、非零百分比（如 `50%`、`100%`），以及书签采样中尺寸接近正圆/全胶囊的渲染节点；排除角标/徽标/开关/头像类元素。
  - `0` 占多数（或与非零同频）时默认圆角即为 `0`。
  - `radius.default`：按钮/输入框众数 → 全页众数 → 回退 `4px`。
  - `radius.image`：媒体/卡片众数 → 继承已检测的 `radius.default` → 回退 `8px`。
  - 最终输出统一钳制在 `0–48px`（且载荷与 API 归一化同样不得将 `0` 当缺失回退）。

### 11.6 行高与字距提取

- **数学表达式与变量展开**：安全递归下降求值器支持 `calc()`、`min()`、`max()`、四则运算与括号（禁用 `eval()`），最多展开 3 层 `var(--name[, fallback])`，可直接解析 Shopify Dawn 等主题表达式（如 `calc(1 + 0.8 / var(--font-body-scale))` → `1.8`、`calc(1 + 0.3 / max(1, var(--font-heading-scale)))` → `1.3`）。
- **单位换算与过滤**：
  - `line-height`：忽略 `normal`/`inherit`/`initial`/`unset`；无单位倍数、`%`（`÷100`）、`em`、`px`（`÷ fontSize`）、`rem`（`×16 ÷ fontSize`）统一换算为无单位倍数，保留范围 `0.85–3.0`（保留 2 位小数）。同时支持解析 `font` 简写中的 `<size>/<line-height>`。
  - `letter-spacing`：忽略 `normal`/`inherit`/`initial`/`unset`；裸 `0`、`em`、`px`（`÷ fontSize`）、`rem`（`×16 ÷ fontSize`）、`%`（`÷100`）统一换算为 `em`，保留范围 `-0.2–0.5em`（保留 3 位小数，`-0` 归零）。
- **优先级 1（CSS 自定义属性意图）**：
  - `font.line-height-title`：`--font-heading-line-height` / `--line-height-heading` / `--line-height-title` / `--leading-tight` 等。
  - `font.line-height-body`：`--font-body-line-height` / `--line-height-body` / `--line-height-base` / `--line-height` / `--leading-normal` 等。
  - `font.letter-spacing-title`：`--font-heading-letter-spacing` / `--letter-spacing-heading` / `--letter-spacing-title` / `--tracking-tight` 等。
  - `font.letter-spacing-body`：`--font-body-letter-spacing` / `--letter-spacing-body` / `--letter-spacing` / `--tracking-normal` 等。
  - `font.letter-spacing-label`：`--font-label-letter-spacing` / `--letter-spacing-label` / `--eyebrow-letter-spacing` / `--button-letter-spacing` / `--tracking-wide` 等。
- **优先级 2（频率 + 语义推断）**：按标题（`h1-h3`/`.title`/`.heading`/`.display`）、正文（`body`/`p`/`main`/`article`/`.rte`/`.prose`）与标签（`button`/`label`/`.eyebrow`/`.badge`/`.caption`/`small`/`nav a` 或 `text-transform: uppercase`）分桶统计众数。
- **默认回退**：行高 `1.3`（标题）/ `1.8`（正文）；字距 `0em`（标题）/ `0.02em`（正文）/ `0.12em`（标签）。

### 11.7 标题清洗与截断

1. **先执行完整 HTML 实体解码**：支持常见命名实体（如 `&ndash;` → `–`、`&mdash;` → `—`、`&amp;` → `&`、`&middot;` → `·`、`&nbsp;` 等）、十进制数字实体（如 `&#8211;` → `–`）与十六进制数字实体（如 `&#x2013;` → `–`）；随后移除换行与 `<>`，压缩连续空白。
2. 若为空则回退至域名（`hostname`）。
3. 若清洗结果本身为纯域名（如 `my-shop.example.com`），保留完整域名，仅做长度截断。
4. 否则按分隔符 `|｜-–—·:：` 取前段（优先按 `|｜·:：` 或带空白边界的 `-`/`–`/`—` 切分，保护 `Coca-Cola | Official`、`dimba–studio | 公式サイト`、`dimba（2025–2026）` 等含无空白连接符的品牌名；若未命中再回退按原始 `-` 切分），取首个非空段。
5. 按 Unicode 字符（`Array.from`）安全截断至最多 **40** 字并去除首尾空白。

### 11.8 基准回归用例（dimba.net）

- **输入特征**：
  - 标题：`dimba&ndash;tokyo ｜ わたしに寄り添う公式ストア` 或 `dimba （ディンバ）｜ わたしに寄り添うライフスタイル`
  - 颜色 CSS 变量：`:root, .color-scheme-1 { --color-background: 255,255,255; --color-foreground: 50,55,73; --color-button: 50,55,73; }`
  - 圆角 CSS 变量：`--buttons-radius: 0px; --inputs-radius: 0; --media-radius: 0px; --product-card-corner-radius: 0px; --popup-corner-radius: 0px;`
  - 排版 CSS：`--font-body-scale: 1.0; --font-heading-scale: 1.0; body { font-size: 15px; line-height: calc(1 + 0.8 / var(--font-body-scale)); letter-spacing: 0.06rem; } h1 { font-size: 28px; line-height: calc(1 + 0.3 / max(1, var(--font-heading-scale))); } .badge { font-size: 12px; letter-spacing: 0.12em; }`
  - 角标点缀：`.cart-count-bubble { background: #D85A3F; border-radius: 4px; }`、`.badge-dot { background: #D85A3F; border-radius: 50%; }`、`.pill { border-radius: 999px; }`
- **期望输出**：
  - `color.bg = #FFFFFF`、`color.text = #323749`、`color.accent = #323749`（**绝非** `#D85A3F`）
  - `radius.default = 0px`、`radius.image = 0px`（预览按钮/卡片/输入框全部直角，不被角标 `4px` 或胶囊 `999px`/`50%` 干扰）
  - `font.line-height-title = 1.3`、`font.line-height-body = 1.8`（1.8–2.0 区间）、`font.letter-spacing-body = 0.064em`、`font.letter-spacing-label = 0.12em`
  - 标题含 `&ndash;` 时正确解码为 `–`（如 `dimba–tokyo`，绝不残留 `&ndash;`）

