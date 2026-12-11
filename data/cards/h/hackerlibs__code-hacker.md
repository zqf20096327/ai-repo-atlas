# hackerlibs/code-hacker

⭐ 54 · Python · MIT · 推送 2026-10-30 · [GitHub](https://github.com/hackerlibs/code-hacker) · 个人维护

**为开发者提供 6 个 MCP 服务器与 62+ 工具的 AI 编程工具链**

将 AI 编程能力拆分为 6 个 MCP 服务器（文件/命令、Git、代码分析、记忆、代码评审、多项目），聚合为 62+ 工具，提供三种使用方式：VS Code Copilot Chat 自定义 Agent、DeepAgent Web 应用、Claude Code 风格终端 TUI，三者共享同一套 MCP 后端。机制上包含 4 个子 Agent、跨会话持久记忆、任务规划、AST 级结构化 diff（ydiff）与两阶段提交（机械变更与逻辑变更分离）。安装器要求 Python 3.11+、uv/pip 与 Git，LLM 调用经 OpenRouter API key 接入。README 以与 Claude Code 的逐项对比作为主要说明方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个 MCP 服务器提供 62+ 工具，三种前端共享同一后端
- AST 级代码评审、health_score 评分与 ydiff 结构化 diff
- 多项目工作区：跨仓库搜索、编辑与协调提交
- 两阶段提交：AI 变更拆分为 #not-need-review 与逻辑提交

## 适用场景

- 在 VS Code、终端或网页中运行自主编程 Agent
- 对项目代码质量做量化评审与结构化 diff 审查
- 跨多个仓库进行协调搜索、编辑与 Git 提交
- 让 AI 修改代码后按两阶段提交便于人工审查

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **6 MCP Servers** powering **62+ tools** for a complete AI programming toolchain. Three ways to use:
> L11: All three modes share the same 6 MCP servers — start once, use anywhere.
> L132: 1. **Separation of Concerns** — Split Claude Code's capabilities into 6 independent MCP Servers, each doing one th

## 星数曲线

```mermaid
xychart-beta
    title "hackerlibs/code-hacker 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-06", "2026-12-11"]
    y-axis "stars" 53 --> 56
    line [55, 54, 54]
```

2026-11-12 55 → 2026-12-11 54（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `7b775513470d` · [字段定义](../../DATASET.md)*
