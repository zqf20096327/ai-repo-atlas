# Wilson1030/riglock

⭐ 109 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Wilson1030/riglock) · [官网](https://wilson1030.github.io/riglock/) · 个人维护 · 中文 README

**为 coding agent 提供冷启动防自审与 0-token Git 守护的编排 CLI**

RigLock 是面向 coding agents 的本地编排与守护工具：将任务按 8 个确定性层级路由（编排/侦察/轻构建/构建/核心/验证/审计/外部研究），强制冷启动验证使作者 dispatch 无法审批自己的产出（author_dispatch_id != verifier_dispatch_id），协调者以 HMAC-SHA256 在 Git 树外签发元数据；本地机械检查与静态守门不消耗 LLM token，默认零遥测、无强制 Git hook。支持 Claude Code、Codex CLI、Cursor 等 host，可作为 CLI 运行或以 5 行配置接入 GitHub Actions。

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

- 冷启动防自审：验证与编写为不同 dispatch，HMAC-SHA256 签名信任边界
- 0-token 静态守门与 deterministic Git 质量门（gate-only 模式无 LLM 可用）
- 支持 Claude Code/Codex CLI/Cursor/Grok 等 8 类 host 的清单与技能目录管理
- 提供 GitHub Action（check/ci-verify 两种模式）与 npx demo 离线演练

## 适用场景

- 阻止 coding agent 审批自己写的编辑
- 在 GitHub Actions 中对 PR 校验签名证明信封
- 按已购订阅的模型数量在 8 层级间确定性路由任务

## 场景标签

`代码审查` · 领域:编码与开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `9011b94692ba` · [字段定义](../../DATASET.md)*
