# GetStream/Agents

⭐ 8,240 · Go · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/GetStream/Agents) · [官网](https://getstream.io/agents/) · 组织维护

**Go 后端框架：构建文本、语音、视频 AI agent**

以 Go 编写的 agent 后端框架，agent 通过文件夹结构与 YAML 定义，配合多语言后端 SDK（Python/Go/Node/Ruby/PHP/.NET/Rust）与客户端 SDK（Swift/Kotlin/React/Flutter 等）。内置知识、技能、工具调用、电话、沙箱、内存、持久化、搜索与连接器（Slack/WhatsApp 等），提供会话监控、token 用量统计与消费限额。支持自托管开源 Go 栈或使用托管版本，托管版提供免费额度与按量计费。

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

- 文件夹结构 + YAML 定义 agent，CLI 一键初始化与测试
- 语音与视频：STT/TTS 路由、接打来电、音频转发与 RTC 加速
- 内置模拟（scripted callers）与监控、token 用量统计与消费限额
- 多语言 SDK 与 Slack/WhatsApp/Salesforce 等连接器、MCP 支持

## 适用场景

- 给自己的应用加上聊天、语音或视频 AI 助手
- 构建可接打电话的语音 agent（客服接单、外呼筛选）
- 需要切换底层模型并控制成本的 agent 平台
- 需要合规（HIPAA/BAA）场景下自托管 agent 后端

## 场景标签

`Agent 框架` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: Stream Agents is a Go backend for building text, voice and video agents.
> L12: 1. Agents are defined in a folder structure + YAML
> L14: 3. All the components you need are integrated with sensible defaults. (Guardrails, Knowledge, Routing, Connectors, 

## 星数曲线

```mermaid
xychart-beta
    title "GetStream/Agents 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 8213 --> 8242
    line [8215, 8216, 8218, 8220, 8223, 8227, 8228, 8225, 8226, 8224, 8227, 8226, 8228, 8229, 8238, 8240]
```

2026-11-18 8,215 → 2026-12-12 8,240（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `6947443a8f6a` · [字段定义](../../DATASET.md)*
