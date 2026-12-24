# mathaix/harness203

⭐ 22 · JavaScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/mathaix/harness203) · [官网](https://claramap.com) · 组织维护

**浏览器内运行的 Chrome 扩展 agent harness，用自己的模型读写网页**

基于 Pi Agent Core 的开源 agent harness，以 Chrome 扩展形式在本地运行 agent 循环，浏览器工具可导航页面、点击、填表、抽取结构化数据、改版式并跨多标签页工作。用户自选模型（Claude、OpenAI、Gemini、OpenRouter 或本地模型），可通过 MCP 连接外部服务、创建可复用 skills、录制 Routines 例程并添加自定义 JavaScript 工具。无后端、无遥测，agent 循环与执行轨迹均保存在本地；安装目前仅支持从源码构建，需 Chrome 116+ 与 Node.js 22.19+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地运行 agent 循环的 Chrome 扩展，无后端、无遥测
- 支持 Claude/OpenAI/Gemini/OpenRouter 或本地模型
- 通过 MCP 服务器、skills、Routines 与 JavaScript 工具扩展
- 权限、审批与执行轨迹管理，购买/发送/删除类操作强制审批

## 适用场景

- 在已登录的网页上总结评论、对比多个定价页并导出 CSV
- 把会议日程页抽取成演讲者表格并下载
- 录制查库存的例程并换参数重放
- 通过 Tavily/Firecrawl 技能查找并筛选本地创作者

## 场景标签

`浏览器自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Harness203 is an open-source agent harness that runs as a Chrome extension.
> L30: Harness203 is an **open-source agent harness** that runs locally in your browser as a Chrome extension. Built on **
> L34: Harness203 manages permissions, approvals and execution traces, giving you visibility into what the agent does at e

## 星数曲线

```mermaid
xychart-beta
    title "mathaix/harness203 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 4 --> 23
    line [5, 9, 11, 14, 15, 17, 18, 22, 22]
```

2026-12-10 5 → 2026-12-24 22（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e26e27dad083` · [字段定义](../../DATASET.md)*
