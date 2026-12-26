# T0ha/camelot

⭐ 32 · Elixir · GPL-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/T0ha/camelot) · [官网](https://camelotai.tech) · 个人维护

**在容器中后台运行编码 agent 的任务看板编排工具**

开源 agent harness：把 Claude Code、Codex、Kimi Code、Antigravity 等 CLI 编码 agent 接入看板工作流，每个 agent 在独立容器中执行 GitHub issues 任务。工作流为六阶段状态机（todo→planning→executing→pr→done），agent 先写计划待用户批准才写代码，PR 合并需人工审查。支持基于订阅额度的调度、多 agent 并行、实时会话流、GitHub App 集成与每用户自动配置的 SSH key。技术栈为 Elixir/Phoenix/Ash/PostgreSQL，提供免费 beta 云版本与自托管核心，二者同一代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 六阶段看板工作流与按优先级的多 agent 任务调度
- human-in-the-loop：agent 先出计划，批准后才执行，PR 合并需审查
- 每任务独立容器运行，WebSocket 实时会话流与完整日志
- 自托管，代码不出本机基础设施；官方云 beta 免费开放

## 适用场景

- 把 GitHub issues 交给后台 agent 处理，本地电脑不被占用
- 并行调度多个编码 CLI agent 跨项目执行任务
- 自托管环境下安全运行 agent 并保留审批环节

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: 🏰 Camelot AI is an open-source agent harness that runs Claude Code, Codex, Kimi Code and
> L39: - **Multi-agent coordination** — Run Claude Code, Kimi Code, Codex and Antigravity agents in parallel across projec
> L143: - **Agent CLI** configs wrap a CLI tool (Claude Code, Kimi Code, Codex or Antigravity) — executable, args, parser,

## 星数曲线

```mermaid
xychart-beta
    title "T0ha/camelot 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 23 --> 33
    line [24, 25, 26, 27, 28, 29, 31, 32]
```

2026-11-27 24 → 2026-12-26 32（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `24f6f024e275` · [字段定义](../../DATASET.md)*
