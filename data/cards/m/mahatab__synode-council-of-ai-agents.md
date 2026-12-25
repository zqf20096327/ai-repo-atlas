# mahatab/synode-council-of-ai-agents

⭐ 63 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/mahatab/synode-council-of-ai-agents) · [官网](https://synode-landing.web.app) · 个人维护

**多模型辩论桌面应用：模型议会讨论并给出综合裁决**

基于 Tauri v2 + React 19 的 macOS/Windows 桌面应用，将多个云/本地模型组成议会回答用户问题。两种模式：议会模式按 Sequential 或 Independent 方式让多模型讨论后由 master model 汇总为最终裁决，支持裁决后 @mention 追问；Direct Chat 提供单模型多轮流式对话。支持 8 家云服务商加 LM Studio 本地模型、实时模型列表发现、token 用量与成本估算、Telegram 机器人、部分服务商的网络搜索工具。需 Rust/Node.js 从源码构建，也提供安装包下载。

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

- 议会模式：多模型顺序或并行讨论，master model 综合裁决，@mention 追问
- 支持 8 家云服务商与 LM Studio 本地模型混编同一议会
- 实时模型发现（用自有 API key 查询服务商模型列表）
- Token 用量与预估美元成本统计，API key 存于系统凭据库

## 适用场景

- 让多个模型就同一问题各自作答并汇总成结论
- 在本地隐私环境下用 LM Studio 模型参与讨论
- 通过 Telegram 在移动设备上使用议会/直聊功能

## 场景标签

`多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L18: Synode is a desktop app for **macOS and Windows** that assembles a **council of AI models** to collaboratively tack
> L28: - **Council Mode** — assemble a panel of AI models for collaborative discussion and a synthesized verdict
> L37: - **8 cloud providers + local models** — Anthropic, OpenAI, Google, xAI, DeepSeek, Mistral, Together AI, Cohere, an

## 星数曲线

```mermaid
xychart-beta
    title "mahatab/synode-council-of-ai-agents 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-03", "2026-12-24", "2026-12-25"]
    y-axis "stars" 59 --> 64
    line [60, 61, 62, 63, 63]
```

2026-11-26 60 → 2026-12-25 63（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `cf2448f48233` · [字段定义](../../DATASET.md)*
