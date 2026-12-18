# ZhangShenao/harness9

⭐ 156 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ZhangShenao/harness9) · [官网](https://zhangshenao.github.io/harness9/) · 个人维护 · 中文 README

**给 Go 开发者的本地优先 Agent 框架：沙箱、MCP、可观测一体**

用 Go 编写的通用 Agent 框架，提供 ReAct 主循环（阻塞与流式两种运行模式）、SQLite 会话持久化与摘要压缩、基于 FTS5 的跨会话长期记忆、原生规划模块、子 Agent 委托与人工审批权限规则。每个工具调用默认在 Docker 容器沙箱中执行，通过 OpenTelemetry 输出追踪与指标，支持 MCP 服务器接入。发行形态包括 Go SDK（go get 嵌入服务）、macOS 原生桌面客户端（Wails + React）与 HTTP/SSE 后端服务。示例使用确定性 in-process provider，无需 API key 即可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 标准 ReAct 循环 + 事件流 SSE 协议（/runs 创建、订阅、取消）
- 工具调用默认运行在 Docker 沙箱，故障时回退本地执行
- SQLite + FTS5 长期记忆与 MEMORY.md 物化视图注入提示
- ScriptedProvider 确定性评测框架与 24 例黄金数据集 CI 门禁

## 适用场景

- 在 Go 服务中嵌入 Agent 运行时执行工具调用任务
- 本地沙箱环境运行代码类 Agent，代码不出机器
- 自托管开发循环：澄清需求、写码测试并开 PR（/autodev）
- 通过 OpenTelemetry 导出 Agent 运行追踪到 Grafana/Jaeger

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Local-First · Lightweight · Complete · Production-Ready general-purpose Agent framework, written in Go.**
> L106: - **Standard ReAct loop** — one LLM call per turn with the full tool list; concurrent tool execution and self-heal
> L135: |**Provider**|Unified LLM interface, OpenAI/Anthropic adapters, real token usage extraction.|


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7bec2c4efce8` · [字段定义](../../DATASET.md)*
