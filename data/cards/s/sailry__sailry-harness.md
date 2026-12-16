# sailry/sailry-harness

⭐ 578 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/sailry/sailry-harness) · [官网](https://sailry.dev) · 组织维护 · 中文 README

**给 Go 开发者的纯 Go AI agent 运行时与原生应用 SDK**

纯 Go 实现的 AI agent 运行时：提供多 Bot/Squad 编排、每 Bot 独立指令与技能、并行子 agent、协调式群聊，以及原生 GPU 桌面（零 Electron）、Flutter 移动端基础与 libp2p 端到端加密 P2P 远程控制（6 位配对+中继回退）。对外公开 Go、Flutter、QuickJS 插件 SDK，可独立运行为基础应用，也可作为下游 AI 产品（如 Sailry Code）的基础库。API 处于 early preview，发布以 SemVer 库标签形式，不含桌面/移动二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 Go 运行时与原生 GPU 桌面，零 Electron/Node.js
- 多 Bot 群组编排、每 Bot 技能与并行子 agent
- 端到端加密 libp2p P2P 远程/移动控制，6 位配对+中继回退
- 公开 Go/Flutter/QuickJS 插件 SDK，支持 MCP

## 适用场景

- 在 Go 项目中嵌入 agent 运行时构建 AI 桌面/移动应用
- 多 Bot 团队协作编排与并行任务执行
- 通过加密 P2P 从手机远程控制桌面 agent

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open-source, pure-Go AI agent runtime, multi-Bot engine, and native app SDK.
> L23: **Sailry Harness** (`github.com/sailry/sailry-harness`) provides the shared **pure-Go agent runtime, multi-Bot & Gr
> L45: - **Model Freedom (BYOK) & Managed Model Seams:** Connect mainstream providers, OpenAI/Anthropic-compatible endpoin

## 星数曲线

```mermaid
xychart-beta
    title "sailry/sailry-harness 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-16"]
    y-axis "stars" 575 --> 578
    line [576, 577, 577]
```

2026-12-12 576 → 2026-12-16 577（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `0a37c72851b9` · [字段定义](../../DATASET.md)*
