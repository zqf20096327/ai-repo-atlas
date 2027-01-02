# mikeyobrien/ralph-orchestrator

⭐ 3,242 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mikeyobrien/ralph-orchestrator) · 个人维护

**AI agent 循环编排器：驱动编码 agent 迭代直到任务完成**

以 Rust CLI 形式提供的编排框架，实现 Ralph Wiggum 技术：将 AI 编码 agent 置于持续循环中直至任务完成（输出 LOOP_COMPLETE 或达迭代上限）。机制包括 hat 系统（专用 persona 通过事件协调）、backpressure 门（测试/lint/类型检查拒绝不完整产出）、持久记忆与任务跟踪、12 个内置 hat 集合。支持 11 种后端 CLI，可作 MCP server 运行，带 Alpha 阶段 web 仪表盘与 Telegram 人机交互通道。需 Rust 工具链与 Node.js >= 18（web 前端），并需至少一个 AI 编码助手 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hat 系统以事件协调专用 persona，12 个内置集合（software-factory、debug、review 等）
- backpressure 门：测试/lint/类型检查拒绝不完整工作
- 多后端：Claude Code、Kiro、Gemini CLI、Codex、Copilot CLI 等 11 种
- MCP server 模式与 Telegram 人在回路（RObot）

## 适用场景

- 让编码 agent 自主迭代完成开发任务而非单次输出
- 用 software-factory 工作流配合 SHA-256 不变量校验产出
- 通过 Telegram 在编排过程中介入回答或给指导
- 以 MCP server 接入兼容客户端管理编排循环

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: A hat-based orchestration framework that keeps AI agents in a loop until the task is done.
> L146: - **Multi-Backend Support** — Claude Code, Kiro, Gemini CLI, Codex, Forge, Amp, Copilot CLI, OpenCode, Pi, Roo, OM
> L198: Ralph is a hat-based orchestration framework that implements the Ralph Wiggum technique — autonomous task completi

## 星数曲线

```mermaid
xychart-beta
    title "mikeyobrien/ralph-orchestrator 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3215 --> 3244
    line [3217, 3221, 3223, 3226, 3227, 3230, 3232, 3234, 3237, 3238, 3239, 3241, 3242, 3242]
```

2026-12-04 3,217 → 2027-01-02 3,242（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6fbff48728f6` · [字段定义](../../DATASET.md)*
