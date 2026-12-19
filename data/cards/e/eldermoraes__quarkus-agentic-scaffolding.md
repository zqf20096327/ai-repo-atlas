# eldermoraes/quarkus-agentic-scaffolding

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/eldermoraes/quarkus-agentic-scaffolding) · [官网](https://www.skills.sh/eldermoraes/quarkus-agentic-scaffolding) · 个人维护

**为 Quarkus+LangChain4j 智能体应用提供脚手架技能与编码规范**

面向 Java 技术栈的 agent 脚手架工件：包含常驻编码规范文件（Claude 用 CLAUDE.md，其他 agent 用 AGENTS.md）和三个技能——setup-agentic-scaffolding 校验工具链并注册 Quarkus Agents MCP 与 context7，scaffold-project 从模板生成新项目或添加 AI service/agent/RAG 管道等组件，audit-project 检查既有项目与规范的符合度。通过 skills CLI 或各 agent 插件市场安装，支持 Claude Code、Codex、Gemini CLI、GitHub Copilot、Cursor、IBM Bob 等多款 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个技能覆盖环境搭建、项目脚手架生成、项目规范审计
- 常驻规范文件 CLAUDE.md/AGENTS.md 随技能自动落入项目根目录
- 注册 Quarkus Agents MCP 与 context7 两个 MCP 服务器
- 通过 npx skills add 一条命令安装到多款支持 Agent Skills 的 agent

## 适用场景

- 快速生成 Quarkus + LangChain4j 智能体应用的起步项目
- 在既有项目中添加 AI service、RAG 管道或 MCP 客户端组件
- 审计现有 Java 项目对脚手架规范的符合情况

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L6: A small, opinionated, distribution-ready artifact for building AI and agent applications on the
> L8: (`CLAUDE.md` for Claude, `AGENTS.md` for Codex, Bob, and Gemini) with three skills that set up the
> L26: The skills.sh CLI detects your agents and installs all three skills

## 星数曲线

```mermaid
xychart-beta
    title "eldermoraes/quarkus-agentic-scaffolding 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-30", "2026-12-19"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-20 27 → 2026-12-19 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d52bfe3dfaef` · [字段定义](../../DATASET.md)*
