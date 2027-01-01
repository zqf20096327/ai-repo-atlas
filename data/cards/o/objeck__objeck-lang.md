# objeck/objeck-lang

⭐ 168 · C++ · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/objeck/objeck-lang) · [官网](https://objeck.org) · 个人维护

**内置 MCP/Agent 与本地模型库的通用编程语言及 JIT 运行时**

Objeck 是一门自带编译器（obc）与 JIT 运行时（obr）的通用编程语言，支持面向对象与函数式风格，覆盖 ARM64/AMD64。语言内置 AI 能力：@tool/@resource/@prompt 声明可将函数暴露为 MCP 工具，obr --mcp 运行 MCP 服务端，支持 typed MCP 客户端、Agent 预算与审批控制；标准库含 OpenAI/Gemini/Ollama/Anthropic 接入、RAG、ML、NLP、OpenCV、ONNX 等。分发 .msi/.pkg/.deb/.tgz 安装包，另提供浏览器 Playground。v2026.11.3 及更早的 Linux 版仅能在 Ubuntu 24.04 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- @tool 文档注释声明工具，schema 由类型生成，程序即 MCP 服务端
- 通过 Ollama 运行本地聊天模型，无需账户或 key
- 内置 RAG、ML、NLP、OpenCV、ONNX、人脸识别、Phi-3 本地模型等标准库
- REPL、VSCode/Sublime/Kate LSP 插件与 DAP 调试器

## 适用场景

- 把函数暴露给 Claude 等 AI 助手，编写 MCP 服务端与客户端
- 在自己电脑上运行本地聊天模型或 Phi-3 做推理
- AI/ML 原型验证、计算机视觉与 Web 服务开发

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L5:  An agentic language and runtime
> L29: Objeck can give AI assistants your own code to use, through MCP (Model Context Protocol). A function is a tool, a p
> L51: - 🤖 **Agents built in** (programs where an AI model calls your code): `@tool`/`@resource`/`@prompt` declarations, `

## 星数曲线

```mermaid
xychart-beta
    title "objeck/objeck-lang 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-09", "2027-01-01"]
    y-axis "stars" 166 --> 169
    line [167, 168, 168]
```

2026-12-03 167 → 2027-01-01 168（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `508fbdd61661` · [字段定义](../../DATASET.md)*
