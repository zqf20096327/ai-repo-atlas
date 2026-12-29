# tyxben/arcana

⭐ 233 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/tyxben/arcana) · [官网](https://tyxben.github.io/arcana/) · 个人维护

**LLM agent 的生产级 Python 运行时：预算控制与检查点恢复**

面向生产环境的 Python agent 运行时，将运行时视为 Agent OS：LLM 负责策略，运行时负责硬边界。核心机制包括发送请求前的 USD/token 硬预算预检门控、基于 SQLite 的跨进程暂停与恢复检查点、按模型的 prompt-cache 计费、L0–L3 上下文压缩与大输出的分页 recall、以及工具与 MCP 的权限策略和子进程隔离。以 PyPI 包分发，附 CLI 诊断、JSONL trace 与 21 个示例脚本，要求 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 硬 USD/token 预算与请求前门控，超限暂停为 SQLite 校验检查点而非崩溃
- 跨进程 resume 恢复运行，支持 additional_budget 与 Pydantic 结构化输出
- 内置 8 家提供商的缓存感知计费率与跨提供商 fallback
- 工具与 MCP 经统一边界：PermissionPolicy、guardrails、子进程隔离与回滚

## 适用场景

- 构建需严格控制成本上限的长期运行 agent
- 预算耗尽后在新进程中断点续跑 agent 任务
- 在多家 LLM 提供商之间切换而不改动工具与预算逻辑
- 对 MCP 工具调用做权限控制与子进程隔离

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Production Python runtime for LLM agents — hard USD/token budgets with zero-infra SQLite pause/resume, cache-aware
> L31: Arcana treats the runtime like an **Agent OS**: **the LLM owns strategy** (direct answer when one call suffices, mu

## 星数曲线

```mermaid
xychart-beta
    title "tyxben/arcana 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 231 --> 234
    line [232, 233, 233]
```

2026-12-26 232 → 2026-12-29 233（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `67616396f387` · [字段定义](../../DATASET.md)*
