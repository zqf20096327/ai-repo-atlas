# rexleimo/aios

⭐ 64 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/rexleimo/aios) · [官网](https://cli.rexai.top/) · 个人维护 · 中文 README

**给编码 agent 加跨会话记忆与验证层的本地控制面**

本地优先的控制面工具，运行在用户已有的编码客户端之上（Codex CLI、Claude Code、Gemini CLI、OpenCode 等），补充三类能力：ContextDB 跨会话项目记忆（pull-based 检索）、多 agent 协作与可断点续跑的 overnight 任务、以及以证据信封（命令、退出码、哈希、测试输出）形式落盘的变更验证。通过 shell 安装脚本或 npm 源码方式分发，需要 Node.js 24 LTS、Git 与至少一个受支持的编码客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ContextDB 跨会话项目记忆，pull-based 检索，数据全部留在本地
- 多 agent 团队拆分并行任务与 checkpoint 断点续跑
- 每次运行产出证据信封（命令/退出码/哈希/测试输出）
- 支持 10 个编码客户端，aios doctor 检测并报告集成状态

## 适用场景

- 让 agent 记住跨会话的项目决策与上下文
- 把大型重构或发布交接任务放到夜间自动跑并断点续传
- 为 agent 的每项变更留存可核验的运行证据
- 在多个编码客户端之间共享同一套项目记忆与工作流策略

## 场景标签

`Agent 记忆` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: > **The local-first control plane for long-horizon coding agents.**
> L18: **It runs on top of the agent you already use** — Codex CLI, Claude Code, Gemini CLI, OpenCode, Hermes, Grok, WorkB
> L171: Native or compatibility integrations for the supported coding clients — same project memory, same workflow policy,

## 星数曲线

```mermaid
xychart-beta
    title "rexleimo/aios 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-04", "2026-12-16", "2026-12-19"]
    y-axis "stars" 61 --> 65
    line [62, 63, 64, 64]
```

2026-11-20 62 → 2026-12-19 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0db9d5f81064` · [字段定义](../../DATASET.md)*
