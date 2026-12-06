# mahatab/synode-council-of-ai-agents

⭐ 62 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/mahatab/synode-council-of-ai-agents) · [官网](https://synode-landing.web.app) · 个人维护

**让多个 AI 模型组议会诊、由主模型出裁决的桌面应用**

基于 Tauri v2 + React 19 的 macOS/Windows 桌面应用，提供两种模式：Council Mode 将多个模型组成议事会，按 Sequential（逐个接续发言）或 Independent（并行独立回答）讨论，再由 master model 汇总生成最终裁决；Direct Chat 支持与单个模型一对一多轮流式对话。支持 8 个云服务商与通过 LM Studio 接入的本地模型，裁决后可用 @提及追问。限制：云模型需自备 API key，本地模型依赖 LM Studio 服务器；亦内置 Telegram bot 与用量成本统计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Council 模式：多模型顺序或并行讨论，master model 汇总裁决
- 支持 8 个云服务商及 LM Studio 本地模型，可在同一议事会混用
- 动态提示工程：master 为各成员生成定制 system prompt
- 逐模型 token 统计与美元成本估算，API key 存于系统凭据库

## 适用场景

- 让多个模型就同一问题分别作答并得到一份汇总结论
- 对比不同模型观点后追问任一成员展开交叉讨论
- 用本地 LM Studio 模型免费离线地参与模型议事

## 场景标签

`多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L22: Synode is a desktop app for **macOS and Windows** that assembles a **council of AI models** to collaboratively tack
> L41: - **8 cloud providers + local models** — Anthropic, OpenAI, Google, xAI, DeepSeek, Mistral, Together AI, Cohere, an
> L96: ### Local Models (LM Studio)

## 星数曲线

```mermaid
xychart-beta
    title "mahatab/synode-council-of-ai-agents 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-03", "2026-12-06"]
    y-axis "stars" 59 --> 63
    line [60, 61, 62, 62]
```

2026-11-26 60 → 2026-12-06 62（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c39c71ef56a5` · [字段定义](../../DATASET.md)*
