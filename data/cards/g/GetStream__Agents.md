# GetStream/Agents

⭐ 8,282 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/GetStream/Agents) · [官网](https://getstream.io/agents/) · 组织维护

**Go 后端框架：构建文本、语音、视频 AI Agent**

Stream Agents 是用 Go 编写的 Agent 后端框架，Agent 通过文件夹结构与 YAML 定义，服务端 SDK 覆盖 Python、Node、Go、Ruby、PHP、.NET、Rust，客户端 SDK 覆盖 Swift、Kotlin、React、Flutter、React Native。内置护栏、知识库、路由、连接器、沙箱、电话、记忆与持久化组件，支持会话监控、token 用量统计与按日/周/月的消费限额，可自托管或使用托管版（含免费额度与按量计费）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件夹结构 + YAML 定义 Agent，CLI 一键初始化与测试
- 文本、语音、视频三类 Agent，多语言服务端与客户端 SDK
- 内置模拟测试与监控，支持 token 用量统计和消费限额
- 连接器生态：Slack、WhatsApp、Salesforce、Notion 等及自定义 MCP 服务器

## 适用场景

- 为自己的应用添加客服/支持类对话 Agent
- 搭建可接打电话的语音 Agent
- 需要可控成本与自托管基础设施的 Agent 部署

## 场景标签

`Agent 框架` `语音 Agent` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L3: Stream Agents is a Go backend for building text, voice and video agents, with server SDKs for Python, Node, Go, Ruby
> L13: 3. All the components you need are integrated with sensible defaults. (Guardrails, Knowledge, Routing, Connectors, 

## 星数曲线

```mermaid
xychart-beta
    title "GetStream/Agents 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 8219 --> 8287
    line [8225, 8226, 8224, 8227, 8226, 8228, 8229, 8238, 8240, 8241, 8243, 8244, 8248, 8250, 8251, 8252, 8254, 8257, 8261, 8264, 8265, 8267, 8274, 8282]
```

2026-12-02 8,225 → 2026-12-31 8,282（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1209d8e5129a` · [字段定义](../../DATASET.md)*
