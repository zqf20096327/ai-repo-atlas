# idavidov13/agentic-playwright

⭐ 330 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/idavidov13/agentic-playwright) · 个人维护

**面向 AI 编码代理的 Playwright 测试脚手架**

以 npm create 初始化的 Playwright + TypeScript 测试脚手架，自带可运行的测试框架：Page Object 模型、fixture 注入、Zod 校验的 API 测试、多浏览器配置、CI 与报告。其特色在代理规则层：一份 AGENTS.md 宪法与 17 个 skills 由 Codex/Cursor/Copilot 原生读取、Claude Code 经 CLAUDE.md 导入，并配 PreToolUse 钩子在写入时拦截 XPath、硬等待等 18 类违规模式，pre-commit 与 CI 复扫同一规则。作者声明这是脚手架而非成品框架，示例文件需替换为真实应用；规则只保证测试形态，测试价值由人工评审决定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AGENTS.md 宪法 + 17 个 skills 自动加载，支持 Claude Code/Codex/Cursor/Copilot
- 写入时钩子拦截 18 类违规模式，pre-commit 与 CI 复扫
- npm create 一条命令完成脚手架、依赖与浏览器安装并跑冒烟测试
- 置信度门控工作流：低于 5 分时代理须停下询问用户

## 适用场景

- 为 Web 项目搭建带 AI 规则约束的 E2E 与 API 测试框架
- 让 AI 编码代理按统一规范生成 Playwright 测试
- 在 CI 中对代理产出的测试做规范漂移扫描

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L14:  Production-grade Playwright + TypeScript Scaffold for Agentic Testing.
> L16:  plus the AI rules your assistant picks up automatically, from the very first prompt.
> L82: - **AI-Assisted Development** -- One orchestrator, `AGENTS.md`, holds the Constitution, the workflow and the Skills

## 星数曲线

```mermaid
xychart-beta
    title "idavidov13/agentic-playwright 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 312 --> 331
    line [313, 315, 318, 319, 321, 322, 321, 322, 324, 325, 326, 328, 329, 330, 330]
```

2026-12-02 313 → 2026-12-31 330（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ca99de409b50` · [字段定义](../../DATASET.md)*
