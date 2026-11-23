<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/ursa-minor-alkaid/Ars-Graphica@main/ars-graphica-icon.svg?v=2" alt="Ars Graphica icon" width="120">
</p>

<h1 align="center"><i>Ars Graphica · 图艺师</i><br>精准 SVG 图形生成</h1>

<p align="center">
  <img src="https://img.shields.io/badge/version-v0.2.2-blue" alt="version">
  <img src="https://img.shields.io/badge/update-2026.11.22-green" alt="update">
  <img src="https://img.shields.io/badge/activation-explicit-red" alt="activation">
</p>

输入文字描述或图片，输出独立静态 SVG 文件，使用文字约束保证文字定位精确、元素对齐、箭头方向正确；**解决了 svg 在流程图中任意出现的细节错位情况**。

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/ursa-minor-alkaid/Ars-Graphica@main/ars-graphica-specimen.svg" alt="Ars Graphica specimen plate: workflow, figure types, and five color palettes" width="820">
</p>

## 项目功能

技能接收文字描述与图片两类输入，产物统一为独立静态 SVG 文件，把规范预算集中投在绘制的精确性上。

- **文字描述 → SVG**（`references/text-to-figure.md`）：解析描述并判定图形类型（流程、时序、数据、机制、对比、架构），按对应类型的构图规则组织结构；缺少必要数据时先提问，不虚构数据
- **图片 → SVG 复刻**（`references/image-replication.md`）：布局识别、元素清单、颜色提取、比例测量四步解析后重建；布局、文字、连线、配色须与原图一致，仅允许字体与细微装饰规范化
- **SVG → 高清 PNG**（`scripts/export-png.mjs`）：按需把 SVG 栅格化为 3× PNG，供文档、论文与演示直接嵌图

---

## 使用

### 安装

- 将 `ars-graphica.zip` 上传到 Agent 客户端的技能上传/安装界面
- 或直接把 `ars-graphica.zip` 发送给模型，协助在客户端安装

### 激活

输入 `/ars`，或直接下达明确的绘制、复刻指令。显式命令即意图，技能无"是否值得可视化"判断及场景路由功能。

### 导出 PNG

SVG 产物需要位图时使用 `scripts/export-png.mjs`。脚本调用本机 Chrome / Edge 无头渲染，不引入 npm 依赖。

```bash
node scripts/export-png.mjs figure.svg
node scripts/export-png.mjs figure.svg figure@300dpi.png --dpi=300
node scripts/export-png.mjs figure.svg --width=1950
node scripts/export-png.mjs figure.svg --white-bg
```

- 默认 3×：960 宽画布输出 2880 px 宽，6.5 in 印刷宽度下约 443 ppi
- 倍率参数 `--scale` / `--dpi` / `--width` / `--height` 四选一；`--dpi` 以 96 CSS DPI 为基准换算
- 默认透明背景（SVG 自身无底色时输出透明通道）；仅需白底时加 `--white-bg`
- 未指定输出路径时，PNG 写入 SVG 同目录同名文件
- 运行环境：Node 22+，本机安装 Chrome 或 Edge；浏览器在非默认路径时用 `--browser=<path>`

---

## 输出

### SVG 产物

- 产物为完整独立的 `.svg` 文件（UTF-8），写入指定路径；未指定时写入当前工作目录
- 默认画布宽 960，画布由内容外接盒与四边同值留白反推（`W = cw + 2M`、`H = ch + 2M`），指定尺寸时从其规定；文件含 `<title>` 与 `<desc>`
- 四边留白同值 M（≥ 28，取 4 的倍数），输出前按内容外接盒逐边复算
- 颜色一律 `var(--token)`，token 声明放在首个 `<style>` 块的 `svg {}` 选择器中
- 纯静态输出：无 `<script>`、无事件属性、无 CDN 引用、无外部库、无 HTML 页面壳

### 配色

切换方式：用所选方案的整套色值替换 token 声明块中的颜色 token；语义色五套共用

| 方案             | 色相构成                | 适用场景                                                     |
| ---------------- | ----------------------- | ------------------------------------------------------------ |
| 雾蓝燕麦（默认） | 灰蓝焦点 + 燕麦次强调   | 通用默认：流程图、架构图、数据图表；论文插图、技术文档       |
| 豆绿陶土         | 灰豆绿焦点 + 陶土次强调 | 生命科学、医学、认知科学                                     |
| 冷紫烟粉         | 冷紫焦点 + 烟粉次强调   | 理论框架、概念结构；数学与物理学领域；逻辑学、分析哲学等     |
| 暖砂绯橘         | 绯橘焦点 + 暖砂次强调   | 工程流程；实践流程、实践操作；行动相关                       |
| 赭黄柠檬         | 赭黄焦点 + 柠檬次强调  | 哲学、语言学；历史、地理；文学、社会科学内容；文献；人文向演示 |

图片复刻默认忠实取原图颜色，指令「用我的配色」时按角色映射表切换到 token 框架。
