# langfuse/langfuse-lite

⭐ 11 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/langfuse/langfuse-lite) · 组织维护

**为代码 agent 提供单进程 SQLite 版本地 Langfuse 追踪调试**

langfuse-lite 是 Langfuse 公共 API 的本地模拟器，面向代码 agent 的追踪与实验场景：单进程、单一 SQLite 文件，无需 Docker、账号或外部数据库。官方 Langfuse SDK（Python/JS）无需改动即可使用，也接受 OpenTelemetry spans；内置查看器、CLI 读取命令、pytest fixtures 与 MCP server 端点。仅覆盖 tracing、scores、datasets 与 experiments，不含 prompt 管理与评测器；无鉴权、单租户，仅限本机监听，非生产用途，官方定位为 beta 实验品，数据可经 push 迁移到 Langfuse Cloud 或自托管 Langfuse。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单进程+单 SQLite 文件，官方 Langfuse SDK 不改代码直接接入
- 接受 OpenTelemetry spans，复用 Langfuse 官方的 span 转换与成本计算代码
- 提供 MCP server 端点与 Langfuse 同名工具，支持 CLI 直接读取数据库
- PyPI 包附带 pytest fixtures 与 serve() 上下文管理器用于测试

## 适用场景

- 沙箱中的代码 agent 需要本地可验证的 LLM 追踪后端
- 在测试中通过 pytest fixtures 对 agent 做追踪断言
- 本地调试后用 push 把数据迁移到 Langfuse Cloud 或自托管实例

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A local Langfuse for code agents: **tracing and experiment runs** in one
> L12: > **Before you use it.** langfuse-lite is a local emulator of Langfuse for
> L44: When code agents add observability or evals to a project, they often name

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-lite 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-23 10 → 2026-12-25 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ae168fd2f27a` · [字段定义](../../DATASET.md)*
