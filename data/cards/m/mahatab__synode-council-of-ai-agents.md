# mahatab/synode-council-of-ai-agents

⭐ 61 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/mahatab/synode-council-of-ai-agents) · [官网](https://synode-landing.web.app) · 个人维护

**桌面应用：多模型委员会辩论，主模型给出裁决**

基于 Tauri v2（Rust 后端 + React 19 前端）的 macOS/Windows 桌面应用。核心机制：用户提问后，多个来自不同供应商的模型组成委员会讨论——Sequential 模式逐个接续回答，Independent 模式并行独立回答，再由指定的 master 模型综合出最终结论；裁决后可 @提及任一成员追问。支持 8 家云供应商 API key 加 LM Studio 本地模型、动态模型列表发现、token 用量与美元成本估算、内置 Telegram bot、4 家供应商的联网搜索。提供 Windows/macOS 安装包，也可从源码构建。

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

- Council/两种讨论模式：Sequential 逐层接续或 Independent 并行独立
- 8 家云供应商 + LM Studio 本地模型，可混合组会
- 动态模型发现：向各供应商实时查询可用模型列表
- token 用量与估算成本统计，API key 存于系统凭据库

## 适用场景

- 让多个模型对同一问题分别作答再综合裁决，减少单一模型偏差
- 通过 LM Studio 在本地隐私环境下参与委员会讨论
- 在 Telegram 上随时向委员会提问
- 跟踪多模型对话的 token 消耗与成本

## 场景标签

`多智能体` `聊天机器人` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L22: Synode is a desktop app for **macOS and Windows** that assembles a **council of AI models** to collaboratively tack
> L41: - **8 cloud providers + local models** — Anthropic, OpenAI, Google, xAI, DeepSeek, Mistral, Together AI, Cohere, an
> L94: ### Local Models (LM Studio)

## 星数曲线

```mermaid
xychart-beta
    title "mahatab/synode-council-of-ai-agents 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-11-30"]
    y-axis "stars" 59 --> 62
    line [60, 61, 61]
```

2026-11-26 60 → 2026-11-30 61（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3ba9c6d175d0` · [字段定义](../../DATASET.md)*
