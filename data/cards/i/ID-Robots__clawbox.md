# ID-Robots/clawbox

⭐ 38 · TypeScript · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/ID-Robots/clawbox) · [官网](https://clawbox.com) · 组织维护

**基于 NVIDIA Jetson 的私人 AI 助理一体机（OpenClaw OS）**

本仓库是随 ClawBox 硬件交付的 OpenClaw OS：运行于 NVIDIA Jetson Orin Nano Super (8 GB)，内置 llama.cpp 本地推理 Gemma 模型，离线可用；首次开机广播 WiFi 热点，经浏览器向导完成设置后提供桌面、文件、聊天等应用。AI agent 通过 MCP 工具操作整机；支持自带 API key（Claude、ChatGPT、Gemini、OpenRouter、xAI）或内置 DeepSeek 额度，云 AI 需显式开启，含 Local-only 模式。可选付费计划提供备份、远程桌面与 Coding Agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端本地推理：Gemma 预装于自带 llama.cpp，离线运行于 Jetson
- OpenClaw agent 经 MCP 工具控制整机文件、设置与应用
- Local-only 模式将全部请求路由到本地并关闭云端 provider
- Coding Agent 在 git worktree 中执行任务并开 PR、自动评审

## 适用场景

- 桌面私有 AI 服务器：本地处理文件与聊天，数据不出设备
- 首次开机扫码/热点向导完成整套设置
- 团队/家庭多用户共用一台设备（组织模式与用户管理）
- 在设备上运行编码任务并提交 GitHub PR

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  ClawBox is a private, always-on AI assistant appliance built on NVIDIA Jetson.
> L33: **ClawBox is a dedicated personal AI assistant appliance made by ID Robots Ltd. that runs the OpenClaw AI agent.** 
> L51: The OpenClaw AI agent controls the entire device through MCP (Model Context Protocol) tools — making ClawBox **an O

## 星数曲线

```mermaid
xychart-beta
    title "ID-Robots/clawbox 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-10", "2026-12-12"]
    y-axis "stars" 33 --> 39
    line [34, 35, 36, 37, 38, 38]
```

2026-11-13 34 → 2026-12-12 38（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a1e27a4ed241` · [字段定义](../../DATASET.md)*
