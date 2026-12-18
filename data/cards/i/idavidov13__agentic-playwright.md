# idavidov13/agentic-playwright

⭐ 324 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/idavidov13/agentic-playwright) · 个人维护

**为 AI 编码助手生成 Playwright 测试的脚手架与规则集**

一个 Playwright + TypeScript 测试脚手架：内置页面对象、API 契约测试、数据工厂、CI 配置等完整可运行的测试框架，并附带 AI 规则文件（AGENTS.md 与 17 个技能），供 Claude Code、Codex、Cursor、GitHub Copilot 等编码助手自动读取。通过写入时钩子阻止 XPath、硬等待等违规范式，提供置信度门控工作流（低于阈值须向用户确认）、预提交漂移检查与上游技能同步机制。定位为脚手架而非成品框架，测试价值仍需人工评审。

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

- AGENTS.md 宪法 + 17 个技能供多种 AI 编码助手自动加载
- Claude Code PreToolUse 钩子在文件写入前阻止 18 类违规范式
- 置信度门控工作流：置信度低于 5 时 agent 须停止并询问用户
- npm create 一条命令完成脚手架、依赖安装与冒烟测试

## 适用场景

- 让 AI 编码助手按统一规范生成 Playwright 测试
- 为已有应用搭建带契约验证的 API 与 E2E 测试框架
- 在 CI 与预提交阶段扫描 AI 生成测试的规范漂移

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L14:  Production-grade Playwright + TypeScript Scaffold for Agentic Testing.
> L82: - **AI-Assisted Development** -- One orchestrator, `AGENTS.md`, holds the Constitution, the workflow and the Skills
> L84: - **Constitution Enforcement Hook** -- `.claude/scripts/enforce_constitution.py` is wired as a Claude Code `PreTool

## 星数曲线

```mermaid
xychart-beta
    title "idavidov13/agentic-playwright 星数(近 18 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 296 --> 326
    line [298, 300, 302, 304, 305, 307, 311, 312, 313, 315, 318, 319, 321, 322, 321, 322, 324, 324]
```

2026-11-19 298 → 2026-12-18 324（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `845a714b7381` · [字段定义](../../DATASET.md)*
