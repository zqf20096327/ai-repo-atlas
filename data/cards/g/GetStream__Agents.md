# GetStream/Agents

⭐ 8,238 · Go · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/GetStream/Agents) · [官网](https://getstream.io/agents/) · 组织维护

**用 Go 快速搭建文本/语音/视频 AI Agent 的后端框架**

以 Go 实现的 Agent 后端，通过文件夹结构加 YAML 定义 agent，配套 Python/Go/Node/Ruby/PHP/.NET/Rust 后端 SDK 与 Swift/Kotlin/React/Flutter/React Native 客户端 SDK。内置知识库、技能、护栏、路由、连接器、电话、沙箱、记忆与持久化等组件，提供 CLI 初始化与测试命令、会话监控、token 用量统计与按日/周/月的消费限额。可自托管或使用其托管版本，托管版含免费额度与按量计费。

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
- 多语言后端 SDK 与五类客户端 SDK（聊天/语音/视频）
- 内置模拟拨测与监控、token 用量统计与消费限额
- 连接器体系覆盖 Slack/WhatsApp/Notion/Salesforce 等，支持 MCP

## 适用场景

- 给自己的应用添加聊天、语音通话与视频 agent
- 构建接听/外呼电话的语音 agent（如订餐、筛选候选人）
- 搭建带知识库与沙箱的客服支持 agent
- 需要切换底层模型并控制成本的团队

## 场景标签

`Agent 框架` `语音 Agent` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L6: Stream Agents is a Go backend for building text, voice and video agents.
> L14: 3. All the components you need are integrated with sensible defaults. (Guardrails, Knowledge, Routing, Connectors, 

## 星数曲线

```mermaid
xychart-beta
    title "GetStream/Agents 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 8213 --> 8240
    line [8215, 8216, 8218, 8220, 8223, 8227, 8228, 8225, 8226, 8224, 8227, 8226, 8228, 8229, 8238]
```

2026-11-18 8,215 → 2026-12-10 8,238（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a338c6896bbd` · [字段定义](../../DATASET.md)*
