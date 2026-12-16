# aeonfun/diel-cloud

⭐ 807 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/aeonfun/diel-cloud) · [官网](https://www.aeon.fun/products#diel-cloud) · 个人维护

**在 GitHub Actions 上全天候无人值守运行的 AI agent 框架**

Diel Cloud 将 AI agent 以 GitHub 仓库 + GitHub Actions 的形式部署运行：技能为一个 SKILL.md 文件（frontmatter + 提示词），按 cron 调度无人值守执行，交付 PR、漏洞披露与报告。同一技能文件经统一 run-harness 契约可在十种 agent CLI 上运行；内置 6 个技能包共 93 个技能，含自愈（评分并修复失败技能）与实例派生（fork 成多节点 fleet）。运行发生在用户自己的仓库与 Actions 上，密钥存于 repo 加密 secrets。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 93 个技能、6 个技能包，技能为单个 SKILL.md 文件
- 同一 SKILL.md 经 run-harness 契约在十种 agent CLI 上运行
- 自愈循环：检测失败运行、评分 1-5、自动修复技能
- browser dashboard / MCP connector / CLI 三种使用路径

## 适用场景

- 定时无人值守地向我的仓库提交 PR 和修复漏洞
- 让 agent 按调度写日报并推送到我的频道
- 把一个 agent fork 成多个专精实例组成 fleet

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11:  AI agents that ship PRs, find bugs and write your reports, 24/7.
> L94:  Ten engines, one socket - a SKILL.md flows through run-harness into any of ten agent CLIs: Claude, Grok, Codex, Pi
> L100: Most agent tools keep you in the loop - approve this call, review this diff. Diel Cloud is built for the work you 


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `64ccc2920303` · [字段定义](../../DATASET.md)*
