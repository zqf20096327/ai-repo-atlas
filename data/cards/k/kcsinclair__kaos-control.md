# kcsinclair/kaos-control

⭐ 19 · Go · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/kcsinclair/kaos-control) · [官网](https://kaos-control.io) · 个人维护

**自托管编排器：按角色门控 SDLC 流程驱动 Claude Code agents**

用 Go 编写的自托管 Claude Code agent 编排器：将想法固化为带 YAML frontmatter 的 markdown 工件，沿 ideas→requirements→plans→tests→release 的角色门控生命周期流转，含血缘 slug 追踪。核心机制是 mediated 驱动——通过 PreToolUse 钩子按 per-agent 路径与 bash 允许/拒绝清单审查每次工具调用，形成硬沙箱与审计轨迹；另支持 claude-code-cli 无沙箱驱动与 Ollama/OpenAI 兼容本地模型。单二进制（约 250 MB）内嵌 SPA，工件存于用户 git 仓库。状态 v0.1.x，1.0 前可能有破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 角色门控工作流状态机与工件血缘追踪（slug + 单调索引）
- claude-mediated 驱动经 PreToolUse 钩子做 per-agent 路径/bash 白名单沙箱
- 按角色分配模型：Opus/Haiku/Ollama 本地模型，按 run 记录 token 开销
- 单 Go 二进制内嵌 Web UI（Kanban、Gantt、3D 图、实时流式运行）

## 适用场景

- 团队在无人值守运行 coding agent 时保留审查、测试与发布纪律
- 需要可审计的 per-agent 沙箱与工具调用记录
- 敏感代码用本地 Ollama 模型处理，不出本机
- 一人开发团队跟踪想法到发布的全过程

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **Self-hosted orchestrator for Claude Code agents.** Drive ideas through a role-gated SDLC — plan → build → test →
> L24: 2. **A mediated Claude driver** that routes every tool call through a `PreToolUse` hook, checked against per-agent 
> L35: - **Pluggable agents** — `claude-code-cli`, `claude-mediated`, `ollama`, plus a `shell-stub` for test scaffolding. 

## 星数曲线

```mermaid
xychart-beta
    title "kcsinclair/kaos-control 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-24"]
    y-axis "stars" 15 --> 20
    line [16, 17, 18, 19, 19]
```

2026-11-25 16 → 2026-12-24 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `a1bafd6af59d` · [字段定义](../../DATASET.md)*
