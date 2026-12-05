# Reider85/OryaCodeAuthorityFirst

⭐ 3 · Go · Apache-2.0 · 推送 2026-11-14 · [GitHub](https://github.com/Reider85/OryaCodeAuthorityFirst) · 个人维护

**记录 AI 编码会话代码来源的 CLI/TUI 溯源工具**

以 Go 编写的单一二进制 CLI，通过通用 git pre-commit 钩子记录 AI 编码会话的来源信息：哪个 agent 修改了哪个文件、来自哪条 prompt、经历哪些迭代，数据存于 .caf/ 目录的 YAML 会话文件。提供 caf who 溯源查询、TUI 仪表盘（5 个组件）、adapters 能力矩阵、doctor 健康检查与 context.md 会话摘要生成。离线运行，默认路径不调用 LLM；钩子为 fail-safe，出错仅警告不阻断提交。当前为 MVP 阶段（0.4.1-mvp.1），scope 冻结，部分功能（决策日志、MCP server、更多 Tier 1 adapter）延后至后续阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 Go 二进制，无 CGO、无运行时依赖、离线且默认无 LLM 调用
- 一个通用 pre-commit 钩子覆盖 25+ AI agent，fail-safe 不阻断提交
- opencode 与 Claude Code 提供原生 Tier 1 adapter，gopls LSP 作为 Tier 4 兜底
- TUI 仪表盘与 caf who 文件级来源查询（session/prompt/iterations）

## 适用场景

- 多人仓库中区分每段代码出自哪个 AI agent 与哪条 prompt
- 审计 AI 编码会话的迭代轨迹
- 为下一个 agent 会话生成 context.md 摘要

## 场景标签

 · 领域:开发者工具/AI 编码治理

## 证据(README 行号)

> L3: **Track who wrote what, when, and why.** CodeAuthorityFirst records provenance for AI coding sessions — which agent 
> L24: |**Universal pre-commit hook**|One `.git/hooks/pre-commit` script fires for *all* AI agents — 25+ covered by a sing
> L15: - **Offline & LLM-free** — no cloud calls, no API keys; the default works without any LLM.

## 星数曲线

```mermaid
xychart-beta
    title "Reider85/OryaCodeAuthorityFirst 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5f55c2c1063d` · [字段定义](../../DATASET.md)*
