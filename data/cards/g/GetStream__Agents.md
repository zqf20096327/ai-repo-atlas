# GetStream/Agents

⭐ 8,264 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/GetStream/Agents) · [官网](https://getstream.io/agents/) · 组织维护

**给开发者的 Go 后端：用 YAML 与 SDK 快速搭建文本/语音/视频 Agent**

Stream Agents 是一个以 Go 实现的 Agent 后端，用于构建文本、语音和视频 Agent，提供 Python、Node、Go、Ruby、PHP、.NET、Rust 等服务端 SDK 与 Swift/Kotlin/React/Flutter 等客户端 SDK。Agent 通过文件夹结构和 YAML 定义，集成路由、知识、工具、MCP、电话、沙箱、记忆与会话持久化等组件；内置模拟与监控、token 统计与消费限额。支持自托管或使用托管版（含免费额度与按量计费），声明 HIPAA/SOC 2/ISO 27001 合规。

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
- 7 种后端语言 SDK 与 4 类客户端 SDK（Swift/Kotlin/React/Flutter）
- 内置 LLM/STT 路由、知识、MCP 工具、电话收拨、沙箱与记忆
- token 用量统计、按日/周/月的消费限额与模拟回归测试

## 适用场景

- 为应用添加文本/语音/视频 AI Agent 能力
- 构建客服支持或内容审核类 Agent
- 需要自托管并控制模型与成本的团队
- 在 Slack/WhatsApp 等渠道接入消息型 Agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Stream Agents is a Go backend for building text, voice and video agents, with server SDKs for Python, Node, Go, Ruby
> L13: 3. All the components you need are integrated with sensible defaults. (Guardrails, Knowledge, Routing, Connectors, 

## 星数曲线

```mermaid
xychart-beta
    title "GetStream/Agents 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 8214 --> 8265
    line [8218, 8220, 8223, 8227, 8228, 8225, 8226, 8224, 8227, 8226, 8228, 8229, 8238, 8240, 8241, 8243, 8244, 8248, 8250, 8251, 8252, 8254, 8257, 8261]
```

2026-11-25 8,218 → 2026-12-24 8,261（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7a318cd78cc4` · [字段定义](../../DATASET.md)*
