# eldermoraes/quarkus-agentic-scaffolding

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/eldermoraes/quarkus-agentic-scaffolding) · [官网](https://www.skills.sh/eldermoraes/quarkus-agentic-scaffolding) · 个人维护

**为 Java 开发者提供 Quarkus+LangChain4j agent 应用的脚手架技能与规范**

面向 Java 技术栈的分发工件：包含三个 Agent Skills（环境检查与 MCP 注册的 setup、端到端生成 Quarkus + LangChain4j 项目的 scaffold-project、按规范审计现有项目的 audit-project）以及始终生效的编码规范文件（Claude 用 CLAUDE.md、其他 agent 用 AGENTS.md）。支持 Anthropic 的 Agent Skills 格式，可通过 skills CLI 一条命令安装到 Claude Code、Codex、Gemini CLI、Copilot、Cursor 等兼容 agent，或以插件市场方式安装。依赖 JDK 25/GraalVM、JBang 与容器运行时，并要求注册 Quarkus Agents MCP 与 context7 两个 MCP 服务器。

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

- 三个技能：环境检查注册 MCP、端到端项目脚手架、现有项目规范审计
- CLAUDE.md/AGENTS.md 常驻编码规范随项目根目录分发
- 支持 Claude Code、Codex、Gemini CLI、Copilot、Cursor 等多种 agent 安装
- 要求 JDK 25/GraalVM、JBang、容器运行时工具链

## 适用场景

- 在 Claude Code/Codex 等 agent 中一键生成 Quarkus + LangChain4j 项目
- 为现有 Java AI 项目添加 AI 服务、agent 工作流、RAG 管道等组件
- 按统一规范审计团队既有项目的结构与约定

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6: A small, opinionated, distribution-ready artifact for building AI and agent applications on the
> L8: (`CLAUDE.md` for Claude, `AGENTS.md` for Codex, Bob, and Gemini) with three skills that set up the
> L40: - **`/scaffold-project`** — creates a new Quarkus + LangChain4j project end-to-end, and also

## 星数曲线

```mermaid
xychart-beta
    title "eldermoraes/quarkus-agentic-scaffolding 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-04 28 → 2027-01-02 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `880e5df9ab42` · [字段定义](../../DATASET.md)*
