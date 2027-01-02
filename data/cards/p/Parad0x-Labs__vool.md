# Parad0x-Labs/vool

⭐ 35 · JavaScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Parad0x-Labs/vool) · [官网](https://vool.dev) · 组织维护

**本地优先的 AI 工作站：桌面+CLI 运行本地/云端模型**

VOOL Goblin 是一款本地优先的 AI 工作站，提供 Tauri v2 桌面应用与 vool CLI 两种形态，运行时零 npm 依赖、仅使用 Node.js 22 内置模块。它自动探测 Metal/MLX、CUDA、ROCm 并选取适配硬件的本地模型（Ollama/LM Studio/llama.cpp），支持本地与云端的混合路由（VOOL Hybrid），升级云端时剥离本地记忆；预付费通道为 VOOL Spark（$5/$15/$10 档位），也可自带 OpenRouter 账户。技能与 MCP 工具在 OS 沙箱内 SHA-256 固定运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 npm 依赖，仅用 Node.js 22 内置模块构建
- 自动探测 Metal/MLX、CUDA、ROCm 并匹配本地模型（Ollama/LM Studio/llama.cpp）
- 本地-云端混合路由，云端升级前剥离本地记忆（KYU）
- 自铸技能与 stdio MCP 工具在 OS Seatbelt 沙箱内 SHA-256 固定运行

## 适用场景

- 在没有云端订阅的情况下离线运行本地模型对话与编码任务
- 通过 vool CLI 在终端或 headless SSH 服务器上使用同一本地引擎
- 需要本地记忆不出机器、云端任务脱敏升级的隐私敏感工作流
- 用预付费 Spark 计划或 OpenRouter BYOK 按需接入 300+ 云端模型

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7:  A clean-sheet, local-first AI workstation for Desktop &amp; Terminal (<code>vool</code>). Not another wrapper aroun
> L50: - **Fully offline `$0` execution with local models** — probes Apple Metal / MLX, NVIDIA `CUDA`, AMD `ROCm`, and SSD
> L51: - **Hybrid local/cloud execution with sterile cloud escalation (`VOOL Hybrid`)** — everyday tasks and private chats

## 星数曲线

```mermaid
xychart-beta
    title "Parad0x-Labs/vool 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 35
    line [15, 6, 7, 24, 25, 33, 33]
```

2026-12-02 15 → 2027-01-02 33（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `a57de4edc8ea` · [字段定义](../../DATASET.md)*
