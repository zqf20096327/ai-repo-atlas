# idavidov13/agentic-playwright

⭐ 330 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/idavidov13/agentic-playwright) · 个人维护

**为 AI 编码代理预置规则与工作流的 Playwright 测试脚手架**

通过 npm create 生成的 Playwright + TypeScript 测试工程模板：内置页面对象、fixture 依赖注入、API 测试（Zod 校验）、多浏览器配置、认证存储态、CI 与 HTML 报告。AI 部分以规则文件为核心：一份 AGENTS.md 宪法、17 个技能文件、Claude Code 写入时钩子（拦截 18 类违规模式）以及提交前/CI 的规则扫描；支持置信度门控工作流，低置信度时要求 agent 停止并向用户提问。前置要求 Node.js 22+、npm 10+ 与可用的 python3。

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

- AGENTS.md 宪法 + 17 个自动加载的技能文件（.claude/skills 与 .agents/skills 同步）
- Claude Code PreToolUse 钩子机械拦截 18 类违规写法，pre-commit 与 CI 复用同一扫描
- 置信度门控工作流：低于 5 分强制 agent 停止提问而非猜测
- npm create 一条命令完成脚手架、依赖安装与冒烟测试

## 适用场景

- 让 Claude Code/Codex/Cursor/Copilot 按统一规范生成 Playwright 测试
- 为团队搭建带 CI 与页面对象模型的 E2E/API 测试工程
- 在 pre-commit 与 CI 阶段强制执行测试编写约定

## 场景标签

`浏览器自动化` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L14:  Production-grade Playwright + TypeScript Scaffold for Agentic Testing.
> L82: - **AI-Assisted Development** -- One orchestrator, `AGENTS.md`, holds the Constitution, the workflow and the Skills
> L83: - **Confidence-Gated Workflow** -- The `ai-native-workflow` skill is the sole entry-point router for non-trivial wo

## 星数曲线

```mermaid
xychart-beta
    title "idavidov13/agentic-playwright 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 314 --> 331
    line [315, 318, 319, 321, 322, 321, 322, 324, 325, 326, 328, 329, 330, 330]
```

2026-12-03 315 → 2027-01-01 330（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b16ef91fcd95` · [字段定义](../../DATASET.md)*
