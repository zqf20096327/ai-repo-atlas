# fugazi/test-automation-skills-agents

⭐ 277 · Java · MIT · 推送 2026-12-01 · [GitHub](https://github.com/fugazi/test-automation-skills-agents) · 个人维护

**面向 QA 自动化工程师的 AI agents/instructions/skills 知识库**

为测试自动化工程师设计的文档型知识库，包含 7 个专用 QA agent、11 个可复用 skills 与跨领域 instructions，覆盖 UI/API/E2E/无障碍测试、flaky 测试排查与框架模式（Playwright TypeScript、Selenium Java）。设计上与工具无关，内容可复制或以 submodule/skills.sh/Claude Code 插件市场方式接入 GitHub Copilot、Claude Code、Cursor 等助手；仓库本身无构建或测试系统，仅有依赖-free 的结构 lint 校验（node scripts/lint-skills.mjs）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个专用 QA agents 与 11 个可复用 skills，覆盖 Playwright/Selenium/无障碍测试
- 工具无关设计：内容可复制进 Copilot、Claude Code、Cursor、OpenCode、Devin Desktop 等工具的规则系统
- skills 采用渐进加载结构（SKILL.md + references/scripts/templates/assets）
- 通过 Claude Code Plugin Marketplace、skills.sh（npx skills add）或 git submodule 安装

## 适用场景

- 让 AI 助手按 Playwright/Selenium 编写与修复 E2E 测试
- 团队共享统一的测试规范与 agent 人设（源码库为唯一真源）
- 排查并稳定 CI 中的 flaky 测试
- 按 ISTQB 对齐做测试规划与文档

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A practical library of **agents**, **instructions**, and **skills** designed specifically for QA Automation Engineer
> L19: > Important: This repository is a **documentation/knowledge base** — no build or test system. The only validation i
> L38: This repo is a **catalog**. Choose the integration style for your tool.

## 星数曲线

```mermaid
xychart-beta
    title "fugazi/test-automation-skills-agents 星数(近 13 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 262 --> 278
    line [263, 264, 265, 267, 269, 270, 271, 272, 273, 275, 276, 277, 277]
```

2026-11-12 263 → 2026-12-11 277（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `de21318f3097` · [字段定义](../../DATASET.md)*
