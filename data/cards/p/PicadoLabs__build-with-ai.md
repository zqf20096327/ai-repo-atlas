# PicadoLabs/build-with-ai

⭐ 14 · JavaScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/PicadoLabs/build-with-ai) · [官网](https://picadolabs.me) · 组织维护

**分阶段引导 AI 构建软件项目的 CLI 与 MCP 服务器**

一个本地运行的 Node.js CLI，将应用开发拆分为结构化的顺序工程阶段：init 选择模板、next 生成注入上下文的提示词、done 记录架构决策到 context.json、export 生成文档并同步编辑器规则文件。内置 11 个工作流模板（Web/SaaS/API/移动端/桌面/扩展/AI Agent 等），支持非交互初始化、CI 运行、BYOK 自主模式（调用模型 API 直接写文件并可闭环验证），以及原生 MCP stdio 服务器。面向使用 AI 工具（网页 UI、IDE 编辑器或本地模型）构建完整软件项目的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个内置工作流模板，覆盖 Web、SaaS、API、移动、桌面、AI Agent 等技术栈
- 决策记录于本地 context.json 并自动注入下游提示词（{{decisions.key}}）
- 原生 MCP 服务器与编辑器规则同步（.cursorrules、CLAUDE.md 等）
- BYOK 自主模式：支持 openai/anthropic/gemini/deepseek/groq/together/ollama，可带 --verify 闭环重试

## 适用场景

- 用 AI 从零搭建一个完整应用时按阶段推进而非一次性提示
- 长会话开发中保留数据库设计、鉴权模型等早期决策不被遗忘
- 团队把自有工程流程封装为自定义/远程模板供成员复用
- 在 CI 或 coding agent 中以无交互方式初始化与推进工作流

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Deterministic, context-aware prompt engine for building complete software projects with any AI.**
> L29: `build-with-ai` solves this by breaking application development into structured, sequential engineering phases. It 
> L36: - **AI Editor Ready**: Ships with a native Model Context Protocol (MCP) server and automatic editor rules synchroni

## 星数曲线

```mermaid
xychart-beta
    title "PicadoLabs/build-with-ai 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-12 11 → 2026-12-25 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `953659f8fcde` · [字段定义](../../DATASET.md)*
