# Wilson1030/riglock

⭐ 181 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Wilson1030/riglock) · [官网](https://wilson1030.github.io/riglock/) · 个人维护 · 中文 README

**给 coding agent 加防自审批与 Git 门禁的本地编排工具**

面向使用 Claude Code、Codex CLI、Cursor 等 coding agent 的开发者：提供多模型分层编排（8 个确定性层级）、冷启动防自审批校验（作者与校验者 dispatch 必须不同）、以及零 token 的静态 Git 门禁。支持 GitHub Actions 中以 0 token 运行 check/ci-verify，无需强制 Git hook，默认零遥测。要求 Python 3.10+ 与 Git，Node.js 仅 TUI 可选；0 提供商时可运行 gate-only 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冷启动校验：author_dispatch_id != verifier_dispatch_id，HMAC-SHA256 签名边界
- 8 层确定性层级路由（编排/侦察/轻构建/构建/核心/校验/审计/外部研究）
- 0-token 静态门禁与 GitHub Action（check / ci-verify 两种模式）
- 支持 Claude Code、Codex、Cursor、Grok、Gemini、DeepSeek 等宿主代理

## 适用场景

- 防止 coding agent 审批自己的代码修改
- 多提供商订阅下按确定性降级矩阵编排 agent 任务
- 在 CI 中对 PR 做零 token 门禁与签名证据校验

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L44: Coding agents frequently verify their own edits, skip checks under context pressure, or run expensive models on tri
> L113: |**Claude Code**|`CLAUDE.md`|`.riglock/manifest.json`|`.claude/skills/`|
> L145: Each orchestrated workflow has one resident coordinator (`TIER_ORCHESTRATE`). It aligns scope and acceptance crite

## 星数曲线

```mermaid
xychart-beta
    title "Wilson1030/riglock 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 69 --> 191
    line [79, 109, 142, 163, 169, 181]
```

2026-12-26 79 → 2027-01-01 181（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `4341c2e32e70` · [字段定义](../../DATASET.md)*
