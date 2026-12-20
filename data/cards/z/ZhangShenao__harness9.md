# ZhangShenao/harness9

⭐ 156 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ZhangShenao/harness9) · [官网](https://zhangshenao.github.io/harness9/) · 个人维护 · 中文 README

**给 Go 开发者的嵌入式本地 Agent 运行时模块**

以 Go SDK 为核心的 Agent harness：面向想把生产级 Agent 循环嵌入自身服务的 Go 开发者，提供工具、记忆、权限等核心模块。另有 macOS 桌面应用（Wails+React）与 HTTP/SSE server 两种运行形态。关键机制包括标准 ReAct 循环、SQLite 会话持久化与压缩、长期记忆（SQLite+FTS5）、MCP 集成、Human-in-the-Loop 权限规则引擎、OpenTelemetry 可观测性。限制：公开 SDK 无会话持久化与工具授权选项，内置工具非安全边界；沙箱仅在 macOS 桌面应用中通过 Docker/Seatbelt 提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种入口：Go SDK（go get）、macOS 桌面应用、HTTP/SSE server 二进制
- SQLite 会话持久化 + LLM 摘要压缩（80% 阈值）与 SQLite+FTS5 长期记忆
- MCP 集成：通过 .mcp.json 接入任意 MCP server，工具透明进入注册表
- OpenTelemetry 跨引擎/LLM 调用/工具执行的追踪与指标，适配 Langfuse/Grafana/Jaeger

## 适用场景

- 把 Agent 循环嵌入自己的 Go 服务，自管工具与权限
- 本地运行 Agent 工作区，会话与审批数据留在本机
- 自托管开发循环：需求澄清→规格确认→子代理编码、测试、开 PR

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10:  A local-first Agent harness you embed in Go.
> L15: harness9 is for Go developers who want a production Agent loop inside their own service: tools, memory, and permiss
> L163: - **MCP integration** — connect any Model Context Protocol server via `.mcp.json`; tools appear transparently in t

## 星数曲线

```mermaid
xychart-beta
    title "ZhangShenao/harness9 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 155 --> 157
    line [156, 156]
```

2026-12-18 156 → 2026-12-20 156（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `87a315a5486a` · [字段定义](../../DATASET.md)*
