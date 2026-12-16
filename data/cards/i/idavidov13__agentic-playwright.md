# idavidov13/agentic-playwright

⭐ 324 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/idavidov13/agentic-playwright) · 个人维护

**为 AI 编码代理提供规则约束的 Playwright 测试脚手架**

一个可直接运行的 Playwright + TypeScript 测试框架模板，内置页面对象、API 契约测试、数据工厂、CI、多浏览器配置与 HTML 报告。其核心机制是用一份 AGENTS.md「宪法」与 17 个技能文件为 Claude Code、Codex、Cursor、Copilot 等 AI 代理提供编码规则，并配一个写入前钩子，在文件落盘前拦截 XPath、硬等待等 18 类违禁模式；同一规则也会在 pre-commit 与 CI 中扫描。README 声明它只保证测试的形式结构，测试价值仍需人工评审；示例文件需替换为用户自己的应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AGENTS.md 宪法 + 17 个技能由 AI 助手自动加载，Claude Code 通过 CLAUDE.md 导入
- PreToolUse 钩子在写入前机械拦截 18 类违规模式，pre-commit 与 CI 同步扫描
- 置信度门控工作流：置信度低于 5 时代理必须向用户追问而非凭猜测出计划
- npm create 一条命令完成脚手架、依赖与浏览器安装并跑通冒烟测试

## 适用场景

- 为 Web 项目搭建带 AI 代理规则的 E2E 与 API 测试框架
- 团队统一约束 AI 生成测试的结构与选择器规范
- 在 CI 与提交阶段自动检测 AI 产出代码的规则漂移

## 场景标签

`浏览器自动化` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L14:  Production-grade Playwright + TypeScript Scaffold for Agentic Testing.
> L82: - **AI-Assisted Development** -- One orchestrator, `AGENTS.md`, holds the Constitution, the workflow and the Skills
> L84: - **Constitution Enforcement Hook** -- `.claude/scripts/enforce_constitution.py` is wired as a Claude Code `PreTool

## 星数曲线

```mermaid
xychart-beta
    title "idavidov13/agentic-playwright 星数(近 17 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 295 --> 324
    line [297, 298, 300, 302, 304, 305, 307, 311, 312, 313, 315, 318, 319, 321, 322, 321, 322]
```

2026-11-17 297 → 2026-12-16 322（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `3e1842eec8fb` · [字段定义](../../DATASET.md)*
