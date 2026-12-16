# dograh-hq/dograh

⭐ 6,420 · Python · BSD-2-Clause · 推送 2026-12-16 · [GitHub](https://github.com/dograh-hq/dograh) · [官网](https://app.dograh.com) · 组织维护

**自托管语音 AI 代理平台：可视化工作流构建与电话集成**

开源可自托管的语音 AI 平台，用于构建生产级语音代理：提供可视化工作流编辑器（节点、指令、工具、转接与结束结果）、浏览器内 Test Audio/Test Chat 测试面板，以及内置 Twilio/Vonage/Telnyx/Plivo/Asterisk ARI 等电话集成。自带默认 LLM/TTS/STT 栈与自动生成密钥，无需 API key 即可启动，也可接入自选提供商（BYOK）。内置 MCP 服务器供 Claude Code/Codex/Cursor 等编码代理创建和编辑工作流。通过一条 Docker 命令自托管，提供 Python 与 Node SDK，另有云版本与企业版选项。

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

- 可视化工作流构建器与浏览器内语音/文本测试
- 内置电话集成（Twilio/Vonage/Telnyx/Plivo/Vobiz/Cloudonix/Asterisk ARI）
- 自带 LLM/TTS/STT 栈，默认无需 API key，支持 BYOK
- MCP 服务器：编码代理可在工作区内创建/编辑代理

## 适用场景

- 搭建呼入/呼出的生产级语音代理（如线索筛选）
- 自托管语音 AI 平台并保留数据在自己基础设施上
- 让编码代理通过 MCP 用自然语言设计语音代理工作流

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: **The open-source, self-hostable alternative to Vapi & Retell** — build production voice agents with a visual workfl
> L130: - Visual workflow builder with start nodes, agent nodes, global instructions, tools, transitions, and end-call out
> L136: - Built-in telephony integrations including Twilio, Vonage, Telnyx, Plivo, Vobiz, Cloudonix, and Asterisk ARI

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `984f6bdf410d` · [字段定义](../../DATASET.md)*
