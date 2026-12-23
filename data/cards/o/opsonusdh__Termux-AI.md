# opsonusdh/Termux-AI

⭐ 30 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/opsonusdh/Termux-AI) · 个人维护

**在 Termux 上运行的开源自主 AI Agent 终端助手**

Orion 是一个面向 Termux 环境的模块化自主 AI Agent，完全在设备端运行，通过免费云 LLM API 做推理。提供终端聊天循环与浏览器界面，包含工具调用、持久会话记忆、语音输入输出、Supervisor→Worker→Critic 多步执行循环、插件系统与 MCP 服务器管理。通过 config/api.keys 配置多 provider 密钥并轮换，支持权限门控（ask/semi/full）。依赖 Python 3.10+ 及一系列 pip/pkg 组件，可选语音、WhatsApp、Google 插件各有额外依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端聊天循环 + Flask 浏览器界面（SSE 流式响应、WebSocket），无前端构建步骤
- /agent 直接代理模式与 /agent auto 的 Supervisor→Worker→Critic 项目任务循环
- 语音输入（Termux-STT）与输出（云语音 + Edge TTS 回退）独立开关
- 插件系统（WhatsApp、Gmail、Google Calendar/Drive）与 MCP 服务器管理

## 适用场景

- 在手机 Termux 里通过终端或浏览器与 Agent 对话完成编码、调试、研究等多步任务
- 用语音免手操作：自动听写发送并朗读回复
- 通过插件让 Agent 操作 WhatsApp、Gmail、Google 日历/网盘
- 配置 MCP 服务器扩展 Agent 可用工具

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: A modular, self-correcting autonomous AI agent for Termux. Orion runs entirely on-device, uses free cloud LLM APIs f
> L54: `python core` starts the chat loop. `/agent` enables a persistent direct-agent conversation for coding, debugging, 
> L107: |`/mcp list · status · tools · add · remove · enable · disable · connect · disconnect · refresh`|Manage MCP server

## 星数曲线

```mermaid
xychart-beta
    title "opsonusdh/Termux-AI 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23"]
    y-axis "stars" 25 --> 31
    line [26, 27, 28, 29, 30, 30]
```

2026-12-05 26 → 2026-12-23 30（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `853f63163dd2` · [字段定义](../../DATASET.md)*
