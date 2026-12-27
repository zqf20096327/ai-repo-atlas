# Wilson1030/riglock

⭐ 142 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Wilson1030/riglock) · [官网](https://wilson1030.github.io/riglock/) · 个人维护 · 中文 README

**为 coding agent 提供多模型编排与冷启动反自审批守护**

一个面向 coding agent 的编排与守护 CLI：将任务路由到 8 个确定性层级，强制冷启动验证（author_dispatch_id != verifier_dispatch_id）防止作者自批自己的修改，用 HMAC-SHA256 签名维护协调者信任边界，并运行 0-token 静态检查与 Git 门禁（默认不强制 Git hook，可通过 --with-hook 开启）。支持 Claude Code、Codex CLI、Cursor、Grok 等宿主，提供 GitHub Action（mode: check / ci-verify）与基准命令。需要 Python 3.10+ 与 Git，Node.js 18+ 仅可选用于交互式 TUI；默认零遥测。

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

- 冷启动反自审批：验证任务派发给独立会话，拒绝 author==verifier 的通过判定
- 8 层确定性层级路由（编排/侦察/轻构建/构建/核心/验证/审计/外部研究）
- 0-token 静态门禁与 HMAC-SHA256 协调者签名边界
- GitHub Action 支持 check 与 ci-verify 两种模式

## 适用场景

- 防止 coding agent 在 CI/PR 流程中自批自己的修改
- 在多模型订阅下按 8 层级路由编排 agent 任务
- 在 0 个 LLM 提供商时仅运行确定性 Git 与静态门禁

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L44: Coding agents frequently verify their own edits, skip checks under context pressure, or run expensive models on tri
> L109: |Host / Agent|Managed Entrypoint|State & Manifest|Skills Directory|

## 星数曲线

```mermaid
xychart-beta
    title "Wilson1030/riglock 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 76 --> 112
    line [79, 109]
```

2026-12-26 79 → 2026-12-27 109（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `e44738806b2d` · [字段定义](../../DATASET.md)*
