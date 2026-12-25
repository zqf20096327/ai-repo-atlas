# HuanMeng-official/LumenFlow

⭐ 28 · Dart · MIT · 推送 2026-12-24 · [GitHub](https://github.com/HuanMeng-official/LumenFlow) · 组织维护 · 中文 README

**本地优先的跨平台 AI 聊天与角色扮演客户端**

基于 Flutter 构建的 AI 聊天与角色扮演客户端，覆盖 Windows/macOS/Linux/Android/iOS。接入 13 个平台与 4 种协议（Responses、Claude Messages、Gemini、Chat Completions），支持流式多模态对话、图像生成（含本地/局域网 ComfyUI）、Agent 工具与 MCP 服务器（带审批门）、13 引擎网页搜索。角色扮演部分提供滚动会话记忆、全局记忆、角色卡与世界信息及角色卡编辑器。数据本地 SQLite 存储，凭据由 OS 安全存储加密。源码构建需 Flutter 3.50+ 及各平台工具链，未提供预编译安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个 AI 平台、4 种协议接入，含任意 OpenAI 兼容端点
- Agent 工具与 MCP 服务器，所有终端/Computer Use/MCP 调用需用户确认
- 滚动会话记忆、全局记忆、角色卡与世界信息及 Character Card Studio
- 局域网手机配对：端到端加密的跨设备会话延续与远程桌面工具执行

## 适用场景

- 在桌面与手机上跨平台使用多个 LLM 服务商的 API
- 配置角色卡与世界信息进行角色扮演对话
- 通过 MCP 与终端工具让模型执行本地操作并逐项审批
- 连接本地或局域网 ComfyUI 生成和编辑图像

## 场景标签

`聊天机器人` `多模态` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L1: LumenFlow
> L11: - **13 AI platforms, 4 protocols** – OpenAI, Claude, Gemini, DeepSeek, Kimi, MiniMax, Zhipu AI, SiliconFlow, Xiaomi
> L13: - **Agent tools & MCP** – built-in utilities, configurable 13-engine web search, importable Skills, desktop termina

## 星数曲线

```mermaid
xychart-beta
    title "HuanMeng-official/LumenFlow 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-26 28 → 2026-12-25 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5291fb9ddecd` · [字段定义](../../DATASET.md)*
