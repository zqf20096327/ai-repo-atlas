# objeck/objeck-lang

⭐ 168 · C++ · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/objeck/objeck-lang) · [官网](https://objeck.org) · 个人维护

**自带编译器与JIT VM的通用编程语言，内置Agent/MCP/LLM库**

Objeck是一门通用静态类型语言，兼具面向对象与函数式范式，自带obc编译器与JIT VM（AMD64/ARM64）。语言内建AI相关能力：通过@tool文档注释将函数声明为工具，程序可作为MCP服务器供Claude Code/Claude Desktop等客户端调用，并提供类型化MCP客户端、带预算与审批的Agent循环、RAG工具包。模型接入支持Anthropic/OpenAI/Gemini API及本地Ollama（无需key）、ONNX Runtime、本地Phi-3。标准库含HTTP/1.1-3、WebSocket、NLP、OpenCV、机器学习等。提供REPL、LSP插件、DAP调试器，Windows/macOS/Linux安装包，另有浏览器Playground。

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

- @tool文档注释声明函数为工具，obr --mcp将程序变为MCP服务器
- 统一AI API接入Anthropic/OpenAI/Gemini，Ollama本地模型无需key
- 内置RAG工具包、机器学习、NLP、OpenCV、ONNX Runtime等库
- JIT编译VM支持AMD64/ARM64，跨Linux/macOS/Windows（含树莓派64位）

## 适用场景

- 把自己的函数以MCP服务器形式提供给AI助手调用
- 不依赖第三方包，在同一语言内做LLM调用、RAG与本地模型推理
- 用带预算与审批机制的Agent循环让模型调用代码完成任务
- 零安装地在浏览器Playground中体验示例程序

## 场景标签

`RAG` `Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: A general-purpose, statically typed language, object-oriented and functional, with its own compiler and JIT VM.
> L30: Objeck can give AI assistants your own code to use, through MCP (Model Context Protocol). A function is a tool, a p
> L63: - 🤖 **Agents built in** (programs where an AI model calls your code): `@tool`/`@resource`/`@prompt` declarations, `

## 星数曲线

```mermaid
xychart-beta
    title "objeck/objeck-lang 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-09", "2027-01-02"]
    y-axis "stars" 166 --> 169
    line [167, 168, 168]
```

2026-12-04 167 → 2027-01-02 168（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4ee3a78c5de9` · [字段定义](../../DATASET.md)*
