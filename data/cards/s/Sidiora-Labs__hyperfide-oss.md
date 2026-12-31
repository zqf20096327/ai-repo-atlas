# Sidiora-Labs/hyperfide-oss

⭐ 584 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Sidiora-Labs/hyperfide-oss) · [官网](https://www.hyperfide.com) · 组织维护 · 中文 README

**面向人机协作的单二进制 agent 工作流引擎**

Hyperfide 是以单个二进制 `hyperfide` 分发的 agent 工作流引擎，为项目维护四类信息并供给人类与 AI agent：源码索引图谱（符号/调用/导入/路由存于本地 SQLite）、内容寻址快照历史、kvx 规格文件生成的任务计划引擎，以及与任务关联的 agent 记忆库。通过 `hyperfide fleet` 以监督进程驱动 Codex 或 Claude Code 会话，在 worktree 中并行执行任务；内置 MCP 服务器暴露 71 个工具。核心循环无网络调用，Jev 判定等功能需设置 API key 且为可选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 源码索引为可查询图谱并存储于本地 SQLite
- 内容寻址快照系统提供提交/历史/差异/恢复，无需外部 VCS
- 规格引擎生成依赖波次任务板，done 需通过可执行验证
- 内置 MCP 服务器向 MCP 兼容 agent 暴露 71 个工具

## 适用场景

- 多 agent 并行处理大型代码库的重构任务
- 跨会话保留项目决策与任务上下文
- 无外部 VCS 时进行快照与历史管理

## 场景标签

`工作流自动化` `Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L45: Hyperfide is an agent workflow engine in a single binary, `hyperfide`. It maintains the four things a project needs
> L49: `hyperfide fleet up` starts a durable, crash-resumable supervisor for the main agent, wave managers and task worker
> L61: **And it is present between the steps, not only at them.** `hyperfide work open` starts with a compact task packet,

## 星数曲线

```mermaid
xychart-beta
    title "Sidiora-Labs/hyperfide-oss 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 580 --> 586
    line [585, 584, 583, 582, 583, 582, 581, 582, 583, 584, 583, 584, 584]
```

2026-12-02 585 → 2026-12-31 584（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `49f3b3198902` · [字段定义](../../DATASET.md)*
