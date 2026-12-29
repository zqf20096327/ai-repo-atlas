# ronnikc/agent-os-protocol

⭐ 12 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/ronnikc/agent-os-protocol) · [官网](https://agent-os-protocol.com) · 个人维护

**AI 编码 agent 编队的本地编排控制层**

一个用于协调多支 AI 编码 agent 编队的协调层：提供本地浏览器控制面板（Agent OS Panel）以启动、监控、审批 agent 任务，agent 经 lobby 通过 boss agent、floor control、任务交接与共享内存协同，配备 141 个专业 agent、141 个技能与 31 个团队预设。通过适配器驱动 Claude Code、Codex、Gemini CLI 或直连 Anthropic/OpenAI/Gemini API，本地优先、provider 中立、Apache-2.0。附 Git worktree 隔离、SQLite WAL 持久化、运行追踪与成本归因。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 141 个专业 agent、141 个技能、31 个团队预设的编队目录
- 经 lobby 协议实现 boss agent、floor control、任务交接与共享内存
- 适配 Claude Code / Codex / Gemini CLI 及直连 API，带故障转移
- 每任务 Git worktree 隔离、Task DAG、Run Trace 与成本归因

## 适用场景

- 用多个专业 agent 并行完成前后端与测试任务
- 本地自托管一个多 agent 协作的 lobby
- 用面板查看 agent 进度、审批请求并归因成本

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L37: Agent OS Protocol is a coordination layer for building software **with fleets of AI coding
> L48: - **Runtime freedom** — drive **Claude Code CLI**, **Codex CLI**, and **Gemini CLI** through a
> L54: It is **local-first** (works with no remote services), **provider-neutral**, and

## 星数曲线

```mermaid
xychart-beta
    title "ronnikc/agent-os-protocol 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-28", "2026-12-29"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-20 11 → 2026-12-29 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `649690defa28` · [字段定义](../../DATASET.md)*
