# nxtg-ai/forge-orchestrator

⭐ 169 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/nxtg-ai/forge-orchestrator) · [官网](https://forge.nxtg.ai) · 组织维护

**为多 AI 编码工具共享仓库提供任务编排、文件锁与知识沉淀的 MCP 服务器**

面向在同一代码库上使用多个 AI 编码工具的团队：Rust 单二进制实现的编排基础设施，提供文件锁（任务声明触碰的文件，冲突则延后启动）、知识捕获（决策/模式自动分类并可跨会话检索）、任务规划（spec 分解为依赖感知任务图）、漂移检测（完成结果与 SPEC.md 对比）和任务看板。以 MCP 服务器形式暴露 12 个工具供任何接入的 AI 客户端使用，支持 headless 模式用于 CI/CD。状态存于 .forge/ 文件系统，无守护进程无数据库。Alpha 阶段，接口可能变更，无 SLA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单 Rust 二进制，零运行时依赖，状态为 .forge/ 文件
- 12 工具 MCP 服务器，任何接入的 AI 客户端可创建/认领/完成任务
- 基于文件声明的任务级文件锁，防多工具并发冲突
- 知识捕获自动分类，支持跨会话检索

## 适用场景

- 多个 AI 编码工具在同一仓库协作时避免接口冲突式返工
- CI/CD 流水线中无头执行编排任务
- 跨会话沉淀团队决策与模式供后续检索

## 场景标签

`编码 Agent` `Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Orchestration for Claude Code on shared repos, with Codex CLI and Antigravity CLI (`agy`) as task runners — single
> L13: It adds file locking, knowledge capture, task planning, drift detection, and multi-tool orchestration to your devel

## 星数曲线

```mermaid
xychart-beta
    title "nxtg-ai/forge-orchestrator 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-25", "2026-12-31"]
    y-axis "stars" 167 --> 170
    line [168, 169, 169]
```

2026-12-02 168 → 2026-12-31 169（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `0c5eba1974e1` · [字段定义](../../DATASET.md)*
