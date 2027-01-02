# nxtg-ai/forge-orchestrator

⭐ 169 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/nxtg-ai/forge-orchestrator) · [官网](https://forge.nxtg.ai) · 组织维护

**为 Claude Code 等多 AI 编码工具在共享仓库上提供任务编排**

单个 Rust 二进制，为在同一仓库上运行多个 AI 编码工具的团队提供编排基础设施：通过文件锁防止任务冲突编辑、跨工具沉淀可检索的决策知识库、按 SPEC.md 生成依赖追踪的任务板、对完成的任务做漂移检测。核心是一个暴露 12 个工具的 MCP 服务器（stdio），任何接入的 AI 客户端可创建、认领、完成任务；Codex CLI 与 Antigravity CLI 作为任务运行器经文件系统约定接入。支持 TUI 仪表盘与面向 CI/CD 的无头执行。处于 alpha 阶段，接口可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 12 工具 MCP 服务器，任何接入的 AI 客户端可创建/认领/完成任务
- 文件锁：任务声明所涉文件，被占用时延迟或拒绝启动
- 知识飞轮：跨工具捕获决策与经验并自动分类、可检索
- forge run 无头模式适配 CI/CD，退出码区分完成/失败/移交

## 适用场景

- 多个 AI 编码工具在同一代码库上并行工作时不互相踩踏
- 把 SPEC.md 拆成带依赖的任务板并交给不同工具执行
- 在 CI 流水线中无头运行编排任务
- 沉淀团队跨迭代的决策与模式供后续检索

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `46af2193a9aa` · [字段定义](../../DATASET.md)*
