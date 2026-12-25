# Wilson1030/RigLock

⭐ 50 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Wilson1030/RigLock) · [官网](https://wilson1030.github.io/RigLock/) · 个人维护 · 中文 README

**为编码 Agent 提供本地编排、防自审与 0-token Git 护栏的 CLI 工具**

以 CLI 与 GitHub Action 形式运行的本地护栏工具：将编码 Agent 的工作按 8 个确定性层级路由，强制冷启动验证（作者 dispatch 不能自审自己的产出），并提供 0-token 静态检查与可选 Git hook。协调者持有 HMAC-SHA256 签名与合并权限，worker 在一次性隔离 Git worktree 中运行。需 Python 3.10+ 与 Git，Node.js 18+ 仅用于交互式 TUI，默认零遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冷启动防自审：author_dispatch_id != verifier_dispatch_id，协调者用 HMAC-SHA256 签名
- 8 层确定性路由（orchestrate/recon/build/core/verify/audit 等）与并发规则
- 0-token 静态门禁与 gate-only 模式，无需任何 LLM provider 即可运行
- 支持 Claude Code、Codex CLI、Cursor、Grok、Gemini 等多种宿主 Agent

## 适用场景

- 为编码 Agent 的 PR 合并加独立验证与签名证据门槛
- 在 CI 中用 GitHub Action 静态检查或验证 proof envelope
- 在仅有 1 个 LLM 订阅时强制隔离作者与验证者
- 离线环境用 gate-only 模式做 Git 与静态质量门禁

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L44: Coding agents frequently verify their own edits, skip checks under context pressure, or run expensive models on tri
> L109: |Host / Agent|Managed Entrypoint|State & Manifest|Skills Directory|
> L145: Each orchestrated workflow has one resident coordinator (`TIER_ORCHESTRATE`). It aligns scope and acceptance crite

## 星数曲线

```mermaid
xychart-beta
    title "Wilson1030/RigLock 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 17 --> 53
    line [20, 50]
```

2026-12-24 20 → 2026-12-25 50（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `566c78eaa49f` · [字段定义](../../DATASET.md)*
