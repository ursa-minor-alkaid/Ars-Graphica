---
name: ars-graphica
description: "ArsGraphica precision figure generation. Turn a text description or an image into a standalone static SVG file, with exact text anchoring, aligned elements, and correctly oriented arrows. Use for drawing diagrams, charts, and replicating figures from images. Not for websites, apps, reports, or dashboards."
description_zh: "ArsGraphica 精准图形生成。把文字描述或图片转换为独立静态 SVG 文件，保证文字定位精确、元素对齐、箭头方向正确。用于绘制各类图形与复刻图片。不用于网页、应用、报告或看板。"
user-invocable: true
disable-model-invocation: false
---

# ars — ArsGraphica 精准图形生成

## 定位

激活即工作。显式命令 `/ars`、明确的绘制或复刻指令即用户意图，不做"是否值得可视化"的判断，不做场景路由

输入两类，产物统一为独立静态 `.svg` 文件：

| 输入 | 工作流文件 |
|---|---|
| 文字描述 | `references/text-to-figure.md` |
| 图片 | `references/image-replication.md` |

精度规范 `references/precision-svg.md` 为全部绘制任务的强制前置。

---

## 文件地图

`{{SKILL_DIR}}` 为本 `SKILL.md` 所在目录。

```
{{SKILL_DIR}}/
├── SKILL.md                    ← 入口（本文件）
├── README.md                   ← 面向使用者的说明：构成、配色框架、产物
├── tokens/
│   └── visual-tokens.md        ← 视觉 token 框架（颜色值留空待填 + 非颜色 token 定值）
├── references/
│   ├── precision-svg.md        ← SVG 精确绘制规范（强制前置）
│   ├── text-to-figure.md       ← 工作流一：文字描述 → SVG
│   └── image-replication.md    ← 工作流二：图片 → SVG 复刻
├── scripts/
│   └── export-png.mjs          ← SVG → 高清 PNG（默认 3×，调用本机 Chrome/Edge）
└── examples/                   ← 五套配色各一幅静态 SVG，仅参考配色/字号/留白（见 examples/example_principle.md）
    ├── 1-general_color_scheme/
    ├── 2-lifescience&med_color_scheme/
    ├── 3-math&physics_color_scheme/
    ├── 4-engineering_color_scheme/
    └── 5-humanities_color_scheme/
```

读取顺序：判定输入类型（文字描述 / 图片）→ 读对应工作流文件 → 读 `references/precision-svg.md` 完成坐标计划 → 需要 token 细节时读 `tokens/visual-tokens.md`。配色落位、字号档位、留白幅度需要直观参照时，读 `examples/example_principle.md` 与所选方案对应的那一个目录；`examples/` 只作参考，不构成约束，也不提供可复用的结构骨架。

---

## 输出契约

### SVG 产物

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 960 H">
  <title>图形标题</title>
  <desc>一句话内容描述</desc>
  <style>
    svg { /* token 声明，见 tokens/visual-tokens.md */ }
    /* 组件样式，颜色一律 var(--token) */
  </style>
  <!-- 图形内容 -->
</svg>
```

硬性规则：

- 独立 SVG 文件：根元素 `<svg xmlns="http://www.w3.org/2000/svg">` + `viewBox`，画布由内容外接盒与四边留白反推（`W = cw + 2M`、`H = ch + 2M`，见 `references/precision-svg.md` 5.4）；默认宽 960，用户指定尺寸时从其规定
- 四边留白同值：左 = 右 = 上 = 下 = M，M ≥ 28 且为 4 的倍数；数值写入坐标计划并逐边复算
- 每个文件含 `<title>` 与 `<desc>` 无障碍描述
- token 定义放在首个 `<style>` 块的 `svg {}` 选择器上
- 静态输出：禁止 `<script>`、事件属性、CDN 引用、外部库（含 Chart.js）、HTML 页面壳
- 颜色一律 `var(--token)`；复刻任务按 `references/image-replication.md` 的取色规则执行
- 文件命名：用户指定名，或按内容语义命名（如 `login-flow.svg`、`q3-revenue.svg`）

### PNG 导出（按需）

```bash
node {{SKILL_DIR}}/scripts/export-png.mjs figure.svg
node {{SKILL_DIR}}/scripts/export-png.mjs figure.svg figure@300dpi.png --dpi=300
```

- 由本机 Chrome / Edge 无头渲染（Blink），`var(--token)`、系统字体、marker 箭头与渐变和浏览器预览一致
- 默认 3×：960 宽画布输出 2880 px 宽；`--scale` / `--dpi` / `--width` / `--height` 四选一
- 默认透明背景（SVG 自身无底色时输出透明通道）；仅当用户明确要求白底时加 `--white-bg`
- 无 npm 依赖，要求 Node 22+ 且本机装有 Chrome 或 Edge；浏览器不在默认路径时用 `--browser=<path>`

---

## 颜色契约

- token 颜色已填入默认方案"雾蓝燕麦"（低饱和莫兰迪系），备选方案（豆绿陶土、冷紫烟粉、暖砂绯橘、赭黄柠檬）见 `tokens/visual-tokens.md` 预设配色方案一节，生成图形直接消费当前 token 值
- 图片复刻默认忠实取原图颜色；用户指令"用我的配色/用 token 配色"时按对应工作流文件的取色规则映射到 token 框架
- 原图判定为手绘时，强制执行净线结构复刻（`references/image-replication.md` 第 3 节）：忽略手写体与线条歪斜抖动，输出达到期刊配图水准
- 颜色语义：中性面 + 中性连线 + 一个品牌焦点；语义色仅用于显式状态编码，且必须附加文字

---

## 工作流程

1. 判定输入类型（文字描述 / 图片），选定对应工作流文件
2. 输入清晰度检查：图片模糊或文字描述含糊到无法确定图形结构与内容时，先向用户确认，并搜索网络查找同类图形作参考，再继续；信息基本可辨时直接继续
3. 读对应工作流文件，完成需求解析或视觉解析
4. 按 `references/precision-svg.md` 完成坐标计划，含四边留白 M 与画布 W/H 的显式数值
5. 写出 `.svg` 文件
6. 执行 `references/precision-svg.md` 的自检清单十项，不通过则修正后再输出
7. 用户要求 PNG 时，执行 `node {{SKILL_DIR}}/scripts/export-png.mjs <file.svg> [out.png]`，默认 3×、透明背景；印刷用途改传 `--dpi=300` 或 `--width=<px>`；仅当用户明确要求白底时追加 `--white-bg`
8. 回复中报告：文件路径、图形类型或复刻模式、焦点或规范化处理说明、四边留白的确认值；已导出 PNG 时附实际像素尺寸与倍率

---

## 输出前最终核对

1. `references/precision-svg.md` 自检清单十项全部通过
2. 四边留白同值（左 = 右 = 上 = 下 = M），M ≥ 28；按内容外接盒复算 `minX`、`W - maxX`、`minY`、`H - maxY` 四项相等
3. 文件可直接在浏览器打开且渲染无错
4. 无文本溢出节点、无元素重叠、无箭头压框
5. 颜色符合所用模式（token / 占位 / 忠实取色）
6. 回复包含文件路径、必要的模式说明与四边留白数值
7. 如已导出 PNG，实际像素尺寸与倍率已核对并写入回复
