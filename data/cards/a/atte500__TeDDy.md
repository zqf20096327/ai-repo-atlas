# atte500/TeDDy

⭐ 35 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/atte500/TeDDy) · [官网](https://pypi.org/project/teddy-cli) · 个人维护

**本地优先的软件工程 harness：把 TDD 等流程嵌入编码 agent**

基于 Python 的 CLI/TUI 编码 agent harness，围绕完整软件交付生命周期组织多个专职 agent（Pathfinder、Architect、Prototyper、Developer、Debugger、Assistant），以 Markdown 文档（规范、架构契约、垂直切片）作为人机协作界面，内置测试驱动开发（Red-Green-Refactor）、六边形架构约束、pre-commit 钩子与 CI/CD 集成。架构本地优先：完全在工作区内运行，无云依赖或遥测，agent 提示词、模板、忽略规则均可由用户定制，每次会话保留可审计的不可变历史。要求 Python 3.11+，通过 uv 或 pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个专职 agent 覆盖对齐、架构、原型、TDD 实现、调试与杂务七阶段流程
- Markdown 作为接口：规范、契约、提示词均为用户可读可改的本地文件
- 本地优先：无云依赖、专有数据库或后台遥测，可审计的会话历史
- 通过 .teddy/prompts、PROJECT.md、justfile、.teddyignore 全面定制工作流

## 适用场景

- 团队想在 AI 编码流程中强制执行 TDD 与架构约束
- 希望完全掌控 agent 系统提示词而非接受厂商隐藏指令
- 在不联网、不依赖云服务的前提下运行编码 agent
- 需要对 agent 的计划与执行留痕以便事后审计

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L35: Skills are designed for task-specific procedures, but stretching them to manage the entire software delivery lifecy
> L48: 2. **Local-first architecture.** Inspired by the UNIX philosophy of small, sharp tools, TeDDy runs entirely inside 
> L69: 1. **Strategic Alignment & Roadmapping:** The **Pathfinder** aligns incoming requests with the product vision, road

## 星数曲线

```mermaid
xychart-beta
    title "atte500/TeDDy 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-19"]
    y-axis "stars" 26 --> 36
    line [27, 29, 30, 31, 32, 33, 34, 35, 35]
```

2026-11-20 27 → 2026-12-19 35（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b3c72c6948b5` · [字段定义](../../DATASET.md)*
