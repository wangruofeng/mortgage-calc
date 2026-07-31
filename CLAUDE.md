# mortgage-calc — 项目约定（给 AI 协作时参考）

纯前端、单文件的房贷计算器。面向人类的说明见 `README.md`；本文件记录**改代码时必须知道的红线与约定**。项目与同级目录 `../emoji-picker`、`../country-info` 等保持同一套设计与代码风格。

## 红线（不要破坏）

- **单文件、零构建、零依赖**：全部 HTML / CSS / JS 都在 `index.html` 一个文件里。**禁止**引入打包器、框架、npm 依赖或构建步骤。
- **纯前端、无后端**：所有计算在浏览器本地完成，不上传任何数据。
- 主题用根元素 `html.dark` 类切换，配色全部走 CSS 变量。
- **渲染用户输入一律 `createElement` / `textContent`**，禁止 `innerHTML` 拼接动态内容（XSS 红线）。`statCard` 中 `fmt()` 生成的纯数字 HTML 与静态 SVG 图标常量除外。

## 核心算法（改前先读）

- `buildSchedule(P, r, n, type, early)` 是唯一的计划生成器：等额本息（`ep`）与等额本金（`epp`）共用，组合贷对两笔贷款分别调用后按期合并。
- 提前还款在 `m === early.month` 期正常还款后执行：
  - `reduce`（期限不变）：对剩余本金重算月供/每期本金。
  - `shrink`（月供不变）：等额本息用 `n' = -ln(1 - P'r/M) / ln(1+r)` 反解剩余期数，月供不够覆盖利息时回退为 reduce；等额本金保持每期本金，剩余期数自然缩短。
- `row.remain` 记录提前还款后的剩余本金（口径已修正，改代码时保持）。
- 改动算法后用 Node 抽取函数验证基准：100 万 / 3.0% / 240 期等额本息 → 月供 5545.98、总利息 331034.23；等额本金总利息 301250。

## 在线地址

已部署到 GitHub Pages：https://blog.wangruofeng007.com/mortgage-calc/
