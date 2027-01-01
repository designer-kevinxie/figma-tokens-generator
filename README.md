# Figma Tokens 生成器（W3C DTCG）

一个**单文件、无依赖、纯前端**的 Figma Design Tokens JSON 生成与编辑工具，直接生成符合 W3C Design Tokens Community Group (DTCG) 规范的 JSON 文件，便于导入 Figma Variables 或前端工程。

- 在线使用（GitHub Pages）：https://designer-kevinxie.github.io/figma-tokens-generator/
- 本地使用：直接用浏览器打开根目录下的 `index.html`，无需构建或联网依赖。

## 核心特性

- **开箱即用的示例设计令牌**：默认预置 26 项设计令牌（`color` 7 项、`radius` 2 项、`spacing` 9 项、`font` 8 项），支持随时「重置示例」。
- **行内即时编辑**：每行均可直接编辑「分组 / 名称 / 类型 / 值」，支持用 `.` 分隔嵌套分组（如 `color.brand`）；颜色令牌配备原生取色器与 Hex 输入双向实时同步。
- **完整增删改查**：支持按分组筛选、实时关键词搜索、新增令牌、单行复制、删除与撤销，自动本地保存编辑状态。
- **右侧 DTCG JSON 实时预览**：语法高亮、行内色块预览、重复路径冲突提示，支持「格式化 / 压缩」切换。
- **导入与导出**：支持一键复制 JSON、下载 `figma-tokens.json`，以及通过拖拽/选择文件或粘贴文本导入已有 JSON 继续编辑（替换或追加合并）。

## 输出格式示例（W3C DTCG）

```json
{
  "color": {
    "accent": {
      "$type": "color",
      "$value": {
        "colorSpace": "srgb",
        "components": [1, 0.302, 0],
        "alpha": 1,
        "hex": "#FF4D00"
      }
    }
  },
  "radius": {
    "default": {
      "$type": "dimension",
      "$value": {
        "value": 4,
        "unit": "px"
      }
    }
  },
  "font": {
    "family-jp": {
      "$type": "fontFamily",
      "$value": "Noto Sans JP"
    }
  }
}
```

## 默认示例令牌清单

| 分组 | 名称 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| `color` | `bg`, `bg-sub`, `text`, `text-sub`, `line`, `accent`, `disabled` | `color` | `#FFFFFF`, `#F4F4F2`, `#111111`, `#6B6B6B`, `#E5E5E0`, `#FF4D00`, `#C9C9C4` |
| `radius` | `default`, `image` | `dimension` | `4px`, `8px` |
| `spacing` | `4`, `8`, `12`, `16`, `24`, `32`, `40`, `56`, `80` | `dimension` | `4px` – `80px` |
| `font` | `family-jp`, `family-en` | `fontFamily` | `Noto Sans JP`, `Inter` |
| `font` | `size-logo`, `size-product-name`, `size-price`, `size-body`, `size-small`, `size-button` | `dimension` | `20px`, `28px`, `24px`, `14px`, `12px`, `15px` |
