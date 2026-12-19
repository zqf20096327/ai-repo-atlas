# everruns/everruns

⭐ 79 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/everruns/everruns) · [官网](https://everruns.com/) · 个人维护

**给 Rust 开发者的 AI agent 框架与持久化运行时**

用 Rust 构建 AI agent 的开源框架与持久化运行时：定义 agent、挂载模型与类型化工具、运行多轮会话，并通过面向应用的 API 观察执行。提供三种运行形态：嵌入 Rust 二进制的框架、独立 agentd 守护进程（可扩展至 Raft 分片与 S3）、自托管完整平台（控制面、PostgreSQL、Web UI、渠道发布）。发布到 Slack、web chat、A2A、webhooks、语音、HTTP、MCP 等渠道，支持组织权限、预算与评测管理，并附威胁模型与安全测试文档。MIT 许可、无公司背景、pre-1.0，处于活跃开发期。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从 Rust 函数自动派生工具 schema，支持文件系统/shell/web/Lua/MCP 边界
- 三种运行形态：内嵌框架、agentd 守护进程、自托管平台（Docker Compose/Kubernetes）
- 提供 Rust/Python/TypeScript SDK 与 OpenAPI 3.0 API
- 带稳定 ID 跟踪的威胁模型与安全测试文档

## 适用场景

- 在 Rust 应用中嵌入多轮 agent 会话与类型化工具调用
- 自托管一个可扩缩的 agent 运行平台并发布到 Slack/webhook 等渠道
- 通过技能文件让编码 agent 代为安装和构建 Everruns 应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Build capable AI agents in Rust. Run them on your own machines.**
> L11: Everruns is an open-source framework and durable runtime for AI agents in Rust.
> L21: Use the framework in your application. When you need a shared runtime, run the

## 星数曲线

```mermaid
xychart-beta
    title "everruns/everruns 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-28", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 70 --> 80
    line [71, 72, 73, 74, 75, 76, 77, 79, 79]
```

2026-11-20 71 → 2026-12-19 79（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d8d3f72e702c` · [字段定义](../../DATASET.md)*
