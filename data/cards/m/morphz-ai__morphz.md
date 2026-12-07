# morphz-ai/morphz

⭐ 38 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/morphz-ai/morphz) · [官网](https://morphz.ai) · 组织维护 · 中文 README

**给持久化 agent 提供结构化上下文运行的 Rust 运行时**

Morphz 是一个用 Rust 编写的开源 agent 运行时，将对话原始日志与活跃认知状态分离：模型负责语义推理与提议，确定性内核执行原子 context_tx 事务、并发线程、跨设备执行与原生 OS 沙箱。可单机以单一原生二进制运行（内嵌 SQLite、Web Dashboard、TUI），也可经 Docker 与外部 PostgreSQL 部署为多实例云服务，并提供 TypeScript/Rust SDK 与 HTTP/WebSocket 契约接入。附研究预印本与冻结评测工件；沙箱在 Windows 上需额外 helper bundle。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原子 context_tx 事务管理结构化工作记忆，保留只读原始历史用于溯源召回
- 单 agent 并发推进多 Thread/Objective，帧级乐观并发自动 rebase
- Fail-closed 原生 OS 沙箱（macOS Seatbelt、Linux Bubblewrap+AppArmor、Windows）与一次性审批
- 模型无关路由支持 OpenAI/Anthropic/Gemini 及兼容端点，附仓库内冻结评测工件

## 适用场景

- 单机运行带持久记忆与并发任务的终端 agent
- 以 Docker + PostgreSQL 部署多实例云服务并隔离执行节点
- 通过 SDK 将业务 API 以 host tool 形式暴露给 agent
- 复现或审计仓库内发布的评测基准工件

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Structured Context Runtime for Durable Agents.
> L32: **Morphz** is an open-source, pure-Rust agent runtime designed to run **standalone on a single machine** (single na
> L188: |**L4 · Execution**|Native OS sandboxes, SSH / `morphz-edge`, Secret Store & LLM routing|`morphz/src/sandbox.rs` ·

## 星数曲线

```mermaid
xychart-beta
    title "morphz-ai/morphz 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-20", "2026-12-07"]
    y-axis "stars" 30 --> 39
    line [31, 37, 38, 38]
```

2026-11-07 31 → 2026-12-07 38（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0190418aefa2` · [字段定义](../../DATASET.md)*
