# aeonfun/diel-cloud

⭐ 810 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/aeonfun/diel-cloud) · [官网](https://www.aeon.fun/products#diel-cloud) · 个人维护

**在 GitHub Actions 上 24/7 运行定时 agent 技能的框架**

以 GitHub 仓库 + Actions 为载体的 agent 运行框架：技能为单个 SKILL.md 文件（frontmatter + 提示词），可定时调度、传递 var 输入、相互链接，并自带运行打分与技能自修复循环。内置 6 个技能包共 93 个技能，覆盖发 PR、部署 Vercel、漏洞扫描、内容生成等。同一技能文件通过 run-harness 契约跑在 11 个 agent CLI 上；运行时数据存于用户仓库，密钥存于 GitHub 加密 secrets。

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

- SKILL.md 单文件技能，93 个技能分 6 个包
- run-harness 契约：同一技能跑在 11 个 agent CLI
- 自修复循环：运行打分 1-5，检测并修复失效技能
- 运行在用户自己的 GitHub Actions，无托管服务器参与

## 适用场景

- 定时让 agent 向我的仓库提交 PR 和修 bug
- 自动扫描依赖项目的漏洞并私下披露
- 让 agent 每天聚合信息并生成内容报告

## 场景标签

`Agent 框架` `网络安全` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L11:  AI agents that ship PRs, find bugs and write your reports, 24/7.
> L92:  Ten engines, one socket - a SKILL.md flows through run-harness into any of ten agent CLIs: Claude, Grok, Codex, Pi
> L98: Most agent tools keep you in the loop - approve this call, review this diff. Diel Cloud is built for the work you w

## 星数曲线

```mermaid
xychart-beta
    title "aeonfun/diel-cloud 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-22", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 806 --> 811
    line [807, 808, 807, 808, 810, 810]
```

2026-12-16 807 → 2027-01-02 810（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b675f6ecb9af` · [字段定义](../../DATASET.md)*
