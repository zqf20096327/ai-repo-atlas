# aeonfun/diel-cloud

⭐ 807 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/aeonfun/diel-cloud) · [官网](https://www.aeon.fun/products#diel-cloud) · 个人维护

**在 GitHub Actions 上 24/7 运行 AI agent 的技能编排平台**

基于 GitHub repo + Actions 的 agent 运行框架：技能是单个 SKILL.md 文件（frontmatter + 提示词），按 cron 调度无人值守运行，跨运行记忆存于 repo 文件，密钥存 GitHub encrypted secrets。内置 6 个技能包共 93 个技能，覆盖提交 PR、部署 Vercel、漏洞扫描私有披露、自写技能；带运行评分 1-5、自修复坏技能、fork 出专用实例组成 fleet 的机制。同一 SKILL.md 经 run-harness 契约跑在 11 个 agent CLI 上；提供浏览器 dashboard、MCP 接入与 Go 单文件的本地 Diel。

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

- 93 个 SKILL.md 技能、6 个技能包，支持 cron 调度与技能链式调用
- run-harness 契约让同一技能跑在 11 个 agent CLI（Claude/Grok/Codex/Qwen 等）
- 自修复循环：运行评分、skill-repair、自写技能（create-skill）
- 每个 run 都发生在用户自己的 GitHub Actions 上，无中心服务器

## 适用场景

- 让 agent 定时给我的仓库提交 PR 和写报告
- 夜里无人值守扫漏洞并私有披露
- 在 ChatGPT/Cursor 里通过 MCP 驱动我的技能并读取输出

## 场景标签

`Agent 框架` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L11:  AI agents that ship PRs, find bugs and write your reports, 24/7.
> L92:  Ten engines, one socket - a SKILL.md flows through run-harness into any of ten agent CLIs: Claude, Grok, Codex, Pi
> L98: Most agent tools keep you in the loop - approve this call, review this diff. Diel Cloud is built for the work you w

## 星数曲线

```mermaid
xychart-beta
    title "aeonfun/diel-cloud 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-18"]
    y-axis "stars" 806 --> 808
    line [807, 807]
```

2026-12-16 807 → 2026-12-18 807（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `73fd6fbb345f` · [字段定义](../../DATASET.md)*
