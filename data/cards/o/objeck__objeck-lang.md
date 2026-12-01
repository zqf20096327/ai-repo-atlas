# objeck/objeck-lang

⭐ 167 · C++ · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/objeck/objeck-lang) · [官网](https://objeck.org) · 组织维护

**内置 Agent/MCP 工具与本地模型接入的编程语言及 JIT 运行时**

Objeck 是一门面向对象与函数式编程语言，配套 JIT 编译的虚拟机，支持 AMD64 与 ARM64。v2026.11.4 起内置 agent 工具链：函数可用 `@tool` 等注释声明为 MCP 工具，`obr --mcp` 直接提供 MCP 服务端与类型化客户端，`API.Agent` 提供带预算、取消与审批的工具调用循环，并通过 Ollama 运行本地模型（无需 API key），另有 ONNX、OpenCV、机器学习库与 LSP/DAP 开发工具。平台提供 .deb/.msi/.pkg/.tgz 安装包，Linux 依赖 glibc 2.28+，musl 发行版不受支持。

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

- `@tool`/`@prompt` 注释声明函数即 MCP 工具，编译器生成 JSON Schema
- API.Agent 提供 provider-neutral 工具循环，支持预算、取消与审批
- OllamaBackend 无需 API key 运行本地模型的 agent 循环
- REPL、LSP（VSCode/Sublime/Kate）、DAP 调试器与在线 Playground

## 适用场景

- 把已有 Objeck 程序暴露为 MCP 服务端供 Claude Code 调用
- 通过 Ollama 在本机无 key 运行 agent 与工具调用
- 用内置库做计算机视觉、Web 服务与机器学习原型

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L21: A function is a tool, a program is an MCP server, and an agent is a loop with limits. A doc comment with `@tool` is
> L38: Serve it to Claude Code, Claude Desktop or any MCP client with `obr --mcp tool.obe`. Then call servers through type
> L242:  * **A toolkit for AI agents** &mdash; `API.Agent` is a provider-neutral tool-use loop for Claude, OpenAI, Gemini 

## 星数曲线

```mermaid
xychart-beta
    title "objeck/objeck-lang 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-01"]
    y-axis "stars" 165 --> 168
    line [166, 167, 167]
```

2026-11-22 166 → 2026-12-01 167（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `f4f0ce5efb47` · [字段定义](../../DATASET.md)*
