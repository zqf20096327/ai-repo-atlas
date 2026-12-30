# dumboai-studio/MemoryH

⭐ 11 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/dumboai-studio/MemoryH) · 组织维护 · 中文 README

**给 AI Agent 提供嵌入式长期记忆存储与检索的 Rust 引擎**

以嵌入式 Rust 引擎形态为 AI Agent 提供记忆存储：MVCC 版本化写入（Put/Replace/Retract 原子提交）、混合词法+向量检索、证据重排序与溯源，内置 9 个 MCP 工具和 stdio/HTTP MCP 服务。提供 Node.js/Python/Rust 三种 SDK 可进程内嵌入，或以本地 server/MCP 二进制运行，无需外部数据库服务。默认零模型关键词模式，可选本地 ONNX/MLX 语义模式或路由到 OpenAI 兼容 API。基于 SQLite 类单目录存储，README 附 LongMemEval-S 与 LoCoMo 基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单目录嵌入式存储，MVCC 版本化与完整审计历史
- 内置 MCP Server（stdio+HTTP）含 9 个记忆工具
- Node.js/Python/Rust SDK 预编译分发，无需 Rust 工具链
- 混合检索+证据重排序，附 LongMemEval-S 95.2% 等基准数据

## 适用场景

- 为 Claude Code/Cursor 等 MCP 客户端添加长期记忆
- 在 Node/Python/Rust 应用中进程内嵌入 Agent 记忆层
- 多个本地 Agent 共享同一记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L23: **MemoryH** unifies MVCC-versioned storage, hybrid retrieval, temporal reasoning, and an MCP server into a **single
> L44: |**1. Server / MCP** (`memoryh-mcp` / `memoryh-server`)|Claude Code, Cursor, Windsurf, Codex, or multi-agent shared

## 星数曲线

```mermaid
xychart-beta
    title "dumboai-studio/MemoryH 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-30"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-26 11 → 2026-12-30 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0e4dcee1af17` · [字段定义](../../DATASET.md)*
