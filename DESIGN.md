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
| `--color-ok-ink` | `#1B5E3F` | 导入 JSON 解析成功提示文本 |

### 2.3 Accent Budget（强调色配额）

活力橙 `#FF4D00` **仅允许**出现在以下 4 处：

1. **主操作 CTA**：顶部栏 `复制 JSON` 与导入弹窗 `确认导入`（同一视图同时最多一个主 CTA）。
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
| **Accent Button** (`复制 JSON`, `确认导入`) | `#FF4D00` 底、`#FFFFFF` 字、4px 圆角 | `#E04300` 底 | `2px solid #FF4D00`、`outline-offset: 2px` | `translateY(0.5px)` | `#F4F4F2` 底、`#C9C9C4` 字、`#E5E5E0` 边、`not-allowed` | — |
| **Dark Button** (`新增令牌`) | `#111111` 底、`#FFFFFF` 字 | `#2B2B2B` 底 | `2px solid #FF4D00`、`outline-offset: 2px` | `translateY(0.5px)` | `#F4F4F2` 底、`#C9C9C4` 字、`#E5E5E0` 边 | — |
| **Secondary Button** (`导入 JSON`, `下载 .json`) | `#FFFFFF` 底、`#111111` 字、`#E5E5E0` 边 | `#F4F4F2` 底、`#C9C9C4` 边 | `2px solid #FF4D00`、`outline-offset: 2px` | `translateY(0.5px)` | `#FFFFFF` 底、`#C9C9C4` 字、`#E5E5E0` 边 | — |
| **Ghost Button** (`重置示例`, `添加一行`) | 透明底、`#6B6B6B` 字 | `#F4F4F2` 底、`#111111` 字 | `2px solid #FF4D00`、`outline-offset: 2px` | 同 Hover | 透明底、`#C9C9C4` 字 | — |
| **Icon Button** (复制/删除行) | `32×32`（触控 `44×44`），行内静默 `opacity: 0.45` | 行 hover 恢复 `1`；删除 hover `#FDF2F2` 底 / `#C62828` 字 | `2px solid #FF4D00`、`outline-offset: 1px`、`opacity: 1` | 同 Hover | `#C9C9C4`、`not-allowed` | — |
| **Filter Tabs** (`全部`, `color`…) | 无边框标签、`#6B6B6B` 字、Mono 计数 | `#F4F4F2` 极轻底、`#111111` 字 | `2px solid #FF4D00` | `aria-pressed="true"`：`#111111` 字 + 底部 `2px solid #111111` 下划线 | — | — |
| **Segmented Control** (`格式化` / `压缩`) | `#F4F4F2` 凹槽 + `#E5E5E0` 边 | 未选文字 `#111111` | `2px solid #FF4D00` | 选中项 `#FFFFFF` 底 + `1px #E5E5E0` 描边 + `#111111` 字 | `#C9C9C4` | — |
| **Token Row Input / Select** | **Ghost-at-rest**：透明底、透明边、`32px` 高、`8px` 左右内边距 | 行悬停露 `#E5E5E0` 边框；输入框悬停 `#C9C9C4` | `:focus` 为 `#FFFFFF` 底 + `#111111` 边；`:focus-visible` 加 `2px solid #FF4D00` | — | `#F4F4F2` 底、`#C9C9C4` 字 | 错误：`#C62828` 边 + `#FDF2F2` 底；警告：行底 `#FFF8EB` |
| **Color Swatch + Hex** | `28×28` 棋盘格底色块、`4px` 圆角、`inset 0 0 0 1px rgba(17,17,17,0.14)` 内描边确保 `#FFFFFF` 可见 | 边框 `#111111` | `:focus-within` `2px solid #FF4D00` | — | — | 非法 Hex 行内提示 + `aria-invalid="true"` |
| **Dimension Control** | 合并 `32px` 框（数值 + `px`/`rem` 单位），与普通输入同享 Ghost-at-rest 样式 | 边框 `#C9C9C4` | `:focus-within` `#111111` 边（键盘加橙环） | — | `#F4F4F2` 底 | 非法数值行内提示 + `aria-invalid="true"` |
| **JSON Preview Panel** | 单色克制高亮：键 `#111111`、`$type`/`$value` `#CC3B00`、字符串 `#4A4A46`、数值 `#111111`、布尔 `#6B6B6B`、标点 `#8C8C85`；左侧行号带 `1px` 竖线分隔 | 行微亮 `rgba(17,17,17,0.03)` | — | — | — | 顶部简洁警告条（SVG 图标 + 摘要） |
| **Inline Row Feedback** | 占满整行第二行（`grid-column: 1 / -1`），平时隐藏 | — | — | — | — | 左侧 `2px` 竖条区分 `error`（`#C62828`）与 `warning`（`#9A5B00`） |
| **Empty State** | 简洁单色图标 + 明确文案 + 恢复按钮（`清除筛选` / `新增令牌` / `导入 JSON` / `恢复示例`） | — | — | — | — | — |
| **Import `<dialog>`** | 原生 `<dialog closedby="any">`，`4px` 圆角，无 `role="dialog"` 冗余属性 | — | `autofocus` 落入粘贴框；Esc / 背景点击关闭 | — | `确认导入` 在无有效 JSON 时 `disabled` | 实时解析状态行（成功 `#1B5E3F` / 失败 `#C62828`） |
| **Toast** | 右下角 `#111111` 底、`#FFFFFF` 字、`4px` 圆角，支持 `撤销` | `撤销` 按钮悬停半透明白底 | `2px solid #FF4D00` | — | — | — |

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

- **面板结构**：右侧 `.preview-pane` 采用 WAI-ARIA `tablist` 双标签切换（`组件预览` 默认激活 / `DTCG JSON`），支持方向键（`←` / `→` / `Home` / `End`）切换。`格式化 / 压缩` 开关仅在 `DTCG JSON` 标签激活时显示；`<= 1120px` 时显示折叠按钮。
- **Mini 页面 Specimen（`.pv-site`）**：完整模拟一个随令牌实时换装的微型页面，自上而下涵盖：顶部导航条（品牌名 / 导航项 / CTA）、Hero（徽标 / 主标题 / 副标题 / 主次禁用按钮）、徽标组与商品/内容卡片（含 `--pv-radius-image` 媒体区与价格行）、表单（默认/聚焦/禁用输入框、自适应下拉框、复选框与可交互开关）及页脚条；下方紧随主题自适应背景的**字阶卡片**、全量**色板**（点击复制 Hex）、**间距标尺**与**圆角示例**。
- **品牌预设栏（`.preset-bar`）**：位于主工作区顶部全宽单行栏，内置 `默认` + 12 个开源品牌预设（Nike、Apple、Linear、Vercel、Stripe、Notion、Airbnb、Spotify、Figma、Shopify、Starbucks、Saint Laurent），数据预置自 [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)（MIT），**不在运行时抓取外部网站**，仅作设计参考，品牌视觉归原品牌所有。来源署名下沉至页面底部静默 `.app-footer`，让 1440px 桌面端完整呈现全部 13 个品牌预设按钮且无横向裁切。
- **实时字体预览（Google Fonts）**：
  - `.pv-stage` 使用双变量隔离：`--pv-font-en`（绑定 `font.family-en`，用于导航、按钮、徽标、价格、页脚品牌与数字示例），`--pv-font-jp`（绑定 `font.family-jp`，用于标题、正文、卡片与表单）。若当前仅存在 1 个有效 `fontFamily` 令牌，则自动通用于全站预览。
  - 输入防抖 `400ms`（切换预设/导入/初始化时立即加载），动态注入 `https://fonts.googleapis.com/css2?family=...:wght@400;500;700&display=swap`，并使用 `fontLoadState` 缓存已加载/加载中/失败字体，避免重复请求。
  - 专有品牌字体（如 `sohne-var`、`SF Pro`、`Nike Futura ND`、`SpotifyMixUI`、`SoDoSans`、`Helvetica_Reg`）映射至最接近的 Google Fonts 开源替代字体，并在 `#pv-font-note` 角落诚实标注实际渲染字体名（如 `渲染字体：Plus Jakarta Sans（替代 sohne-var）`）。
  - 字体名经过白名单清洗防止 CSS/URL 注入；字体不存在或加载失败时移除 `<link>`、回退至系统字体栈并在 `#pv-font-note` 提示，不空白、不报错。字阶区 5 行右侧统一展示 `<渲染字体名> · <字号>`。
- **导入与导出（`DTCG JSON` / `DESIGN.md` / `HTML / CSS`）**：
  - 导入弹窗支持切换或自动识别 `DTCG JSON`、`DESIGN.md` 与 `HTML / CSS` 三种格式，支持将 `rgb()`/`rgba()` 转为 Hex 并尽力解析颜色、字体族、圆角、间距与字号，未匹配核心槽位回退默认值并在状态行提示。
  - 导出栏新增 **`下载 DESIGN.md`**（`buildDesignMdOutput()`），生成含 YAML frontmatter 与 Markdown 表格的规范文件，可直接回导本工具闭环编辑。
- **从网页提取（`#extract-dialog`）**：三条路径并行，兼顾动态体验与离线/鉴权场景：
  1. **输入网址提取（后端 API，主推）**：调用顶层可配置常量 `EXTRACT_API = 'https://tokens.kevinx.cc/api/extract'`（`POST`，请求体 `{ url }`，15s 超时）。兼容 `{ tokens: [...], designMd: '...', source: { url, title } }` 与 `{ error: '...' }`；`tokens` 兼容扁平对象、DTCG `$type`/`$value` 与点号路径，缺失时自动回退解析 `designMd`。服务不可用/超时/报错时给出清晰中文提示，并引导改用书签或一键切换 `粘贴 HTML / CSS`。
  2. **书签工具（本地只读采样）**：可拖入书签栏的零网络请求脚本，仅读取目标页计算样式（背景、次背景、文字、次文字、描边、强调色、字体、字号、圆角、间距、阴影），生成 `DESIGN.md` 复制到剪贴板，并以 UTF-8 Base64URL 经 `#extract=` hash 传入本工具自动载入预览（随后 `history.replaceState` 清理 hash）。
  3. **粘贴 HTML / CSS 源码**：直接复用 `#import-dialog` 的 `HTML / CSS` 模式解析样式。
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

- **动态全量展示**：色板展示全部 `color` 令牌（点击复制 Hex，色值行瞬时反馈「已复制」）；间距标尺与圆角示例分别展示全部 `spacing.*` 与 `radius.*` 的 `dimension`/`number` 令牌，按像素等价值升序排列。某类令牌清空时展示单行轻量空提示，不崩溃。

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
