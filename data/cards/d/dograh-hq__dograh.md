# dograh-hq/dograh

⭐ 6,410 · Python · BSD-2-Clause · 推送 2026-12-15 · [GitHub](https://github.com/dograh-hq/dograh) · [官网](https://app.dograh.com) · 组织维护

**自托管开源语音 AI 平台：可视化构建生产级语音代理**

Dograh 是可自托管的开源语音 AI 平台，面向需要构建呼入/呼出语音代理的团队。提供可视化工作流编辑器（起始节点、代理节点、工具、转移与结束结果）、浏览器内语音/文本测试面板、知识库、Webhook 与工具调用；内置 Twilio/Vonage/Telnyx/Plivo/Asterisk ARI 等电话集成，支持 BYOK 自选 LLM/STT/TTS，也可用自带栈免 API key 启动。附带 MCP server 供编码代理直接在工作区内创建与修改工作流，提供 Python/Node SDK。部署为单条 Docker 命令，默认启动 trycloudflare 快速隧道；匿名遥测可通过环境变量关闭；另有企业版与托管云版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可视化工作流构建器 + Test Audio/Test Chat 测试面板
- 内置 Twilio/Vonage/Telnyx/Plivo/Asterisk ARI 电话集成与人工转接
- BYOK：任意 LLM/STT/TTS 提供商，或使用自带栈免 API key
- MCP server：Claude Code/Codex/Cursor 等编码代理可直接创建与编辑工作流

## 适用场景

- 搭建呼入/呼出语音代理处理客户来电与外呼
- 自托管部署以满足数据驻留要求
- 用编码代理通过 MCP 批量创建和修改语音工作流
- 通过 Python/Node SDK 程序化创建代理和发起外呼

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: **The open-source, self-hostable alternative to Vapi & Retell** — build production voice agents with a visual workfl
> L113: ## Build Agents with MCP
> L130: - Visual workflow builder with start nodes, agent nodes, global instructions, tools, transitions, and end-call out

## 星数曲线

```mermaid
xychart-beta
    title "dograh-hq/dograh 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 6137 --> 6434
    line [6161, 6184, 6217, 6230, 6236, 6240, 6243, 6251, 6269, 6276, 6279, 6283, 6289, 6296, 6308, 6324, 6329, 6334, 6346, 6352, 6365, 6384, 6389, 6397, 6402, 6410]
```

2026-11-17 6,161 → 2026-12-16 6,410（+249）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `eeb36ad862c1` · [字段定义](../../DATASET.md)*
