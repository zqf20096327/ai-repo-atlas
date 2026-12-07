# objeck/objeck-lang

⭐ 167 · C++ · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/objeck/objeck-lang) · [官网](https://objeck.org) · 个人维护

**为 AI/agent 开发者提供内置 MCP 与模型库的编程语言运行时**

Objeck 是一门面向对象与函数式编程语言，带 AMD64/ARM64 JIT 编译的 VM。README 定位为 agent 语言与运行时：函数可用 @tool 注解声明为工具并作为 MCP 服务器运行，内置 agent 循环（预算、取消、审批、AgentScope）、ML/NLP/CV 标准库与本地及托管模型接入。面向需要用单一语言构建 agent 工具与服务程序的开发者。安装方式为 deb/pkg/tgz 安装包，另有在线 Playground。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- @tool/@resource/@prompt 注解声明 MCP 工具，obr --mcp 直接提供服务
- API.Agent 提供多后端 agent 循环，含预算、取消与审批
- 内置 ML、NLP、CV、LLM 库与 Ollama 本地模型接入
- REPL、VSCode/Sublime/Kate 的 LSP 插件与 DAP 调试器

## 适用场景

- 用函数注解把程序发布为 MCP 工具供 agent 客户端调用
- 接入 Ollama 本地模型构建 agent 程序
- AI/ML 原型开发与计算机视觉应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: An agentic language and runtime
> L43: - 🤖 **Agents built in**: `@tool`/`@resource`/`@prompt` declarations, `obr --mcp` servers, typed MCP clients, budget
> L249:  * **A toolkit for AI agents** &mdash; `API.Agent` is a provider-neutral tool-use loop for Claude, OpenAI, Gemini 

## 星数曲线

```mermaid
xychart-beta
    title "objeck/objeck-lang 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-07"]
    y-axis "stars" 165 --> 168
    line [166, 167, 167]
```

2026-11-22 166 → 2026-12-07 167（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0eb4fc82a001` · [字段定义](../../DATASET.md)*
