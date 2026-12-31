# ganapativs/microcharts

⭐ 209 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ganapativs/microcharts) · [官网](https://microcharts.dev) · 个人维护

**给 React 开发者的词级内嵌图表库，含 106 种图表类型**

面向 React 应用与 AI 回复场景的词级图表组件库：106 种类型分核心/决策/表现/前沿四类，从 data 渲染 SVG 并自动生成无障碍文本摘要，静态版本零运行时依赖、无客户端 JS，交互版本经 /interactive 子路径提供悬停、键盘导航与读屏播报。主题经 CSS 变量与预设控制。为模型提供 /llms.txt、catalog.json、OpenAPI 等机器可读端点，并附带基于 stdio 的 MCP 服务器（find_microchart / get_microchart / render_microchart 三个工具），可在 Claude Desktop、Claude Code、Cursor、VS Code 中使用，无需账号或 API key。React 18/19，ESM-only，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 106 种词级图表类型，静态包体 1.08–4.27 kB gzip，CI 硬性限制交互图表 7 kB 以下
- 每张图自动生成可随数据更新的 role=img 无障碍摘要
- RSC/SSR 安全：默认导出无 hook、零客户端 JS，交互独立子路径
- 附带 stdio MCP 服务器与 /llms.txt、catalog.json、OpenAPI 机器可读端点

## 适用场景

- 在聊天或流式 AI 回复的句子中间插入小型图表
- 在表格单元格、KPI 卡片等紧凑界面展示数据
- 为数据密集型仪表盘补充可访问的内嵌图表
- 让 AI 助手通过 MCP 选择并渲染图表 SVG

## 场景标签

 · 领域:前端/数据可视化

## 证据(README 行号)

> L20: microcharts ships **106 small React chart components** made to sit inside an interface: a sentence, a table cell, a
> L172: `@microcharts/mcp` runs locally over stdio so an assistant can call

## 星数曲线

```mermaid
xychart-beta
    title "ganapativs/microcharts 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-16", "2026-12-31"]
    y-axis "stars" 208 --> 211
    line [209, 210, 209, 209]
```

2026-12-02 209 → 2026-12-31 209（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8dd154bef2fe` · [字段定义](../../DATASET.md)*
