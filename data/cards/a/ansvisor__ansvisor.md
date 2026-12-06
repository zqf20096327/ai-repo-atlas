# ansvisor/ansvisor

⭐ 267 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ansvisor/ansvisor) · [官网](https://ansvisor.com) · 组织维护

**AI 搜索可见性营销平台：追踪品牌在 AI 回答中的呈现**

面向营销者与 SEO/AEO 从业者的开源平台，每天在 ChatGPT、Gemini、Google AI Overviews 等 14 个 AI 平台上运行品牌相关 prompt，记录可见性、提及、引用、位置与搜索量，并将变化整理为 Action Center 中的待办动作。内置 Content Agent 依据品牌事实起草和修改页面，支持定时运行的 agent、与转化/收入打通的 AI 流量分析，并通过 MCP server 供 Claude、ChatGPT、Cursor 等客户端读取数据。前端 Next.js、后端 Express，依赖 Supabase 与至少一个 AI Provider；MIT 许可自托管，另有商业云版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 14 个 AI 平台的每日品牌可见性、提及、引用与位置追踪
- Action Center 将可见性变化转为可审批的动作并度量效果
- Content Agent 依据 prompt 与被引用页面起草/修复页面
- MCP server 供 Claude/ChatGPT/Cursor 读取数据并生成草稿

## 适用场景

- 追踪品牌在 ChatGPT、Gemini 等 AI 回答中的曝光与引用情况
- 对比竞争对手的 AI 搜索声量并找出未被引用的来源
- 让 AI agent 定时监测数据并生成待审批的内容修改
- 将 AI 带来的访问与转化数据关联到收入分析

## 场景标签

`AI 写作` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L22: People now ask ChatGPT, Gemini and Google AI which product to buy. Ansvisor tracks how your brand shows up in those
> L42: - **Write and fix pages** — The Content Agent drafts and fixes pages from your prompts, fan-out queries and cited p
> L118: |**AI Provider** (at least one)|Brand tracking across AI engines|OpenAI / Google Gemini / Anthropic|

## 星数曲线

```mermaid
xychart-beta
    title "ansvisor/ansvisor 星数(近 19 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 151 --> 277
    line [161, 234, 237, 238, 239, 241, 242, 243, 246, 247, 249, 250, 253, 258, 260, 262, 265, 266, 267]
```

2026-11-06 161 → 2026-12-06 267（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ca91e6c4cef3` · [字段定义](../../DATASET.md)*
