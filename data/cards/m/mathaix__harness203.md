# mathaix/harness203

⭐ 22 · JavaScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/mathaix/harness203) · [官网](https://claramap.com) · 组织维护

**浏览器侧栏 AI 助手 Chrome 扩展：用自己的模型读写网页**

开源的 Chrome 扩展形态 agent harness，基于 Pi Agent Core 在浏览器本地运行 agent 循环。用户可通过聊天让模型总结评论、对比多个标签页的定价、把页面内容抽取为可导出的表格、编辑页面 HTML/CSS，并用 Routines 录制并重放任务。模型可接入 Claude、OpenAI、Gemini、OpenRouter 或本地模型，支持通过 MCP 服务器、可复用 skills 和自定义 JavaScript 工具扩展。Agent 循环本地运行，请求直连所选模型提供方；含权限审批、执行 trace，不收集遥测。当前版本为实验性质，仅能从源码安装，需 Chrome 116+ 与 Node.js 22.19+。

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

- 基于 Pi Agent Core 的本地 agent 循环，以 Chrome 侧栏面板交付结果
- 支持 Claude/OpenAI/Gemini/OpenRouter/本地模型与 MCP 服务器接入
- 多标签页对比、DOM 表格抽取导出、页面编辑与 CSS Hooks
- 权限审批、运行 trace、skills 变更失效校验等安全机制

## 适用场景

- 在购物页总结差评主题、对比多个定价页的月费
- 把会议日程页抽取成演讲者 CSV 表格
- 录制供应商查货流程并用不同零件号重放
- 翻译网页选中文本、隐藏广告并整理周末活动列表

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Harness203 is an open-source agent harness that runs as a Chrome extension.
> L31: Harness203 is an **open-source agent harness** that runs locally in your browser as a Chrome extension. Built on **
> L142: Harness203 is experimental and currently installs from source. You'll need **Chrome 116+**, **Node.js 22.19+** and

## 星数曲线

```mermaid
xychart-beta
    title "mathaix/harness203 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-26"]
    y-axis "stars" 4 --> 23
    line [5, 9, 11, 14, 15, 17, 18, 22, 22]
```

2026-12-10 5 → 2026-12-26 22（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `67ed594e05b3` · [字段定义](../../DATASET.md)*
