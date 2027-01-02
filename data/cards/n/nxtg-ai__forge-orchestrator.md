# nxtg-ai/forge-orchestrator

⭐ 169 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/nxtg-ai/forge-orchestrator) · [官网](https://forge.nxtg.ai) · 组织维护

**给多 AI 编码工具共享仓库用的任务编排与文件锁服务**

单一 Rust 二进制的 MCP 服务器，为在同一仓库上使用多个 AI 编码工具的场景提供编排基础设施：文件锁防止并发任务冲突，任务板按依赖追踪并分配给各工具，知识库自动分类捕获决策与模式，漂移检测将完成任务与 SPEC.md 比对。以 Claude Code 为编排对象，Codex CLI 与 Antigravity CLI（agy）作为任务运行器；12 个 MCP 工具经 stdio 暴露给已连接的 AI 客户端。状态存于 .forge/ 目录文件，无守护进程与数据库。当前为 alpha 阶段，接口可能变更。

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

- 文件锁机制：任务声明所涉文件，被占用时延后启动
- 12 工具 MCP 服务器（stdio），任何连接的 AI 客户端可创建/认领/完成任务
- forge plan --generate 从规格生成依赖感知的任务图
- 无守护进程、无数据库，状态即 .forge/ 目录文件；v1.8 起可作 Rust 库使用

## 适用场景

- 多个 AI 编码工具在同一仓库并行工作，避免互相覆盖改动
- CI/CD 中以 forge run 无头模式自主执行任务
- 跨多个迭代沉淀团队决策与模式到可检索知识库
- 用漂移检测核对完成任务是否偏离 SPEC.md

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: **Orchestration for Claude Code on shared repos, with Codex CLI and Antigravity CLI (`agy`) as task runners — single
> L13: It adds file locking, knowledge capture, task planning, drift detection, and multi-tool orchestration to your devel
> L94: |MCP server|12 tools accessible by any connected AI tool via stdio, including `forge_create_task`|

## 星数曲线

```mermaid
xychart-beta
    title "nxtg-ai/forge-orchestrator 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-25", "2027-01-02"]
    y-axis "stars" 167 --> 170
    line [168, 169, 169]
```

2026-12-04 168 → 2027-01-02 169（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `4bb23965c6ee` · [字段定义](../../DATASET.md)*
