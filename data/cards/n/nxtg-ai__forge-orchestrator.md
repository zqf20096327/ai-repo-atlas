# nxtg-ai/forge-orchestrator

⭐ 168 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/nxtg-ai/forge-orchestrator) · [官网](https://forge.nxtg.ai) · 组织维护

**面向多 AI 编码工具共享仓库的 MCP 编排服务器**

单个 Rust 二进制的 MCP 编排服务器，为在同一仓库上运行多个 AI 编码工具（Claude Code 为主、Codex CLI 与 Antigravity CLI 作为任务执行器）提供共享状态层：文件锁、任务板、知识库、事件日志存于 .forge/ 目录，12 个 MCP 工具向任何接入的 AI 客户端暴露编排状态。支持 forge plan 规格生成任务图、TUI 仪表盘与面向 CI 的无头运行；漂移检测需 openai brain，默认规则版不评分。处于 Alpha 阶段，接口可能变更。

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

- 12 个 MCP 工具经 stdio 向任意接入的 AI 客户端暴露任务/锁/知识状态
- 文件锁：任务声明所触文件，持有锁时其他任务认领被拒
- 知识飞轮：决策与经验自动分类存入 .forge/knowledge/ 可跨会话检索
- forge run 无头自主执行与 TUI 仪表盘；可作 Rust 库 forge_orchestrator 使用

## 适用场景

- 多个 AI 编码工具共用一个代码库时避免相互覆盖
- 通过共享任务板与文件锁协调任务分工
- 用 CI 无头模式自主执行任务流水线
- 沉淀并跨会话检索项目决策与经验

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Orchestration for Claude Code on shared repos, with Codex CLI and Antigravity CLI (`agy`) as task runners — single
> L13: It adds file locking, knowledge capture, task planning, drift detection, and multi-tool orchestration to your devel

## 星数曲线

```mermaid
xychart-beta
    title "nxtg-ai/forge-orchestrator 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-20", "2026-11-22", "2026-12-07"]
    y-axis "stars" 161 --> 169
    line [162, 165, 166, 167, 168, 168]
```

2026-11-07 162 → 2026-12-07 168（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `91a717a982f7` · [字段定义](../../DATASET.md)*
