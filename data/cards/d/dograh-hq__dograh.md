# dograh-hq/dograh

⭐ 6,468 · Python · BSD-2-Clause · 推送 2026-12-24 · [GitHub](https://github.com/dograh-hq/dograh) · [官网](https://app.dograh.com) · 组织维护

**自托管开源语音 AI 平台：可视化搭建语音代理并接电话**

一个可自托管的开源语音 AI 平台，用于构建和运行语音代理：提供可视化工作流编辑器（起始节点、代理节点、工具调用、转接与挂断结果）、浏览器内语音与文本测试面板、内置电话集成（Twilio/Vonage/Telnyx/Plivo/Asterisk ARI 等）以及 MCP 服务器，供 Claude Code、Cursor 等编码代理在工作区内创建和修改工作流。自带默认 LLM/TTS/STT 栈（无需 API key），也支持 BYOK 接入任意提供商；通过一条 Docker 命令自托管启动，另提供 Python/Node SDK 与托管云版本。启动脚本默认收集匿名遥测，可用 ENABLE_TELEMETRY=false 关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可视化工作流构建器：节点编排、工具调用、知识库、QA 节点与 webhook
- BYOK：可自接入任意 LLM/TTS/STT 与电话提供商，也自带默认栈免 API key
- 内置 Twilio/Vonage/Telnyx/Plivo/Vobiz/Cloudonix/Asterisk ARI 电话集成与人工转接
- MCP 服务器：编码代理可检视、创建、修改语音代理工作流

## 适用场景

- 自托管搭建呼入/呼出语音代理（如销售线索筛选）
- 用浏览器音频/聊天面板快速迭代语音代理提示词
- 通过电话渠道部署带人工转接的客服/外呼流程
- 让 Claude Code 等 MCP 客户端代为设计和修改语音工作流

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: **The open-source, self-hostable alternative to Vapi & Retell** — build production voice agents with a visual workfl
> L130: - Visual workflow builder with start nodes, agent nodes, global instructions, tools, transitions, and end-call out
> L136: - Built-in telephony integrations including Twilio, Vonage, Telnyx, Plivo, Vobiz, Cloudonix, Asterisk ARI and Dial

## 星数曲线

```mermaid
xychart-beta
    title "dograh-hq/dograh 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 6257 --> 6487
    line [6276, 6279, 6283, 6289, 6296, 6308, 6324, 6329, 6334, 6346, 6352, 6365, 6384, 6389, 6397, 6402, 6410, 6420, 6427, 6428, 6430, 6434, 6441, 6448, 6453, 6461, 6468]
```

2026-11-27 6,276 → 2026-12-26 6,468（+192）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `75472654e584` · [字段定义](../../DATASET.md)*
