# aeonfun/diel-cloud-aeon

⭐ 14 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/aeonfun/diel-cloud-aeon) · [官网](https://t.me/aeon_agent) · 组织维护

**给开发者的定时自治 agent 平台：在 GitHub Actions 上跑技能**

Diel Cloud 将 agent 运行装载到用户自己的 GitHub 仓库与 Actions 上：技能以单个 SKILL.md 文件定义（frontmatter + 提示词），内置 6 个技能包共 99 个技能，按 cron 调度无人值守运行，覆盖提交 PR、部署到 Vercel、漏洞披露、报告输出等。支持十种 agent CLI 作为 harness（同一 result/usage/session 契约），带自修复循环（评分、检测、修复技能）、实例分叉成集群、只读保护与密钥加密存储等护栏。浏览器仪表盘或终端脚本初始化，运行发生在用户自己的 Actions 上。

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

- SKILL.md 单文件技能，6 个技能包共 99 个技能，cron 定时调度
- run-harness 契约统一接入 10 种 agent CLI（Claude、Grok、Codex、Kimi、Cursor 等）
- 自修复循环：运行评分、心跳检测、技能修复与自我改进
- 运行在用户自己的 GitHub Actions 上，密钥存于仓库加密 secrets

## 适用场景

- 定时无人值守地为开源仓库提交 PR、扫描并披露漏洞
- 用 cron 安排每日摘要、行情监控、内容生成类技能
- 把一个 agent 分叉成多个专职实例组成集群管理
- 通过 MCP 连接器从 ChatGPT/Claude/Cursor 里驱动自己的 agent

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11:  AI agents that ship PRs, find bugs and write your reports, 24/7.
> L94:  Ten engines, one socket - a SKILL.md flows through run-harness into any of ten agent CLIs: Claude, Grok, Codex, Pi
> L100: Most agent tools keep you in the loop - approve this call, review this diff. Diel Cloud is built for the work you 

## 星数曲线

```mermaid
xychart-beta
    title "aeonfun/diel-cloud-aeon 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-24"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-16 13 → 2026-12-24 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `be79e0f6d934` · [字段定义](../../DATASET.md)*
