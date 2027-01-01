# ID-Robots/clawbox

⭐ 295 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/ID-Robots/clawbox) · [官网](https://clawbox.com) · 组织维护

**跑在 NVIDIA Jetson 上的私有 AI 助手整机系统**

本仓库是 OpenClaw OS，预装在 ClawBox 硬件整机（ID Robots 出品）上的操作系统：基于 NVIDIA Jetson Orin Nano Super (8GB)，本机运行 llama.cpp 与 Gemma 模型，支持完全离线的本地推理，也可通过自有 API key 接入 Claude、ChatGPT、Gemini、OpenRouter、xAI。首次开机广播 WiFi 热点，手机浏览器完成设置向导后提供 Chrome OS 风格桌面，AI agent 通过 MCP 工具控制整机，附带密码管理、文件备份、Coding Agent、组织多用户等应用。可选付费计划仅增加用量、备份与远程桌面等附加项。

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

- 预装 Gemma 并以本机 llama.cpp 在 Jetson 上推理，无需 API key、可离线
- Local-only 模式将请求全部路由到设备并关闭云服务商
- AI agent 通过 MCP 工具控制整个设备，可在对话中创建文件与应用
- 支持 Claude/ChatGPT/Gemini/OpenRouter/xAI 自有 key，另含内置 DeepSeek 用量

## 适用场景

- 搭建不依赖云端的桌面私有 AI 助手与家庭服务器
- 让 AI 助手在本机代为管理文件、浏览器和自动化任务
- 为团队成员提供受限的多用户 AI 工作站

## 场景标签

`AI 助手` `编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L5:  ClawBox is a private, always-on AI assistant appliance built on NVIDIA Jetson.
> L36: **ClawBox is a dedicated personal AI assistant appliance made by ID Robots Ltd. that runs the OpenClaw AI agent.** 
> L54: The OpenClaw AI agent controls the entire device through MCP (Model Context Protocol) tools — making ClawBox **an O

## 星数曲线

```mermaid
xychart-beta
    title "ID-Robots/clawbox 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-21", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 323
    line [37, 38, 39, 194, 297, 296, 295, 295]
```

2026-12-03 37 → 2027-01-01 295（+258）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `860cf4897082` · [字段定义](../../DATASET.md)*
