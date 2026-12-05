# objeck/objeck-lang

⭐ 167 · C++ · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/objeck/objeck-lang) · [官网](https://objeck.org) · 个人维护

**带内置 Agent/MCP 与本地模型支持的面向对象编程语言及 JIT 运行时**

一种面向对象与函数式编程语言，配备 JIT 编译的 VM，支持 AMD64 与 ARM64。v2026.11.4 引入 Agent 工具集：函数通过 `@tool` 等注解声明即成为 MCP 工具，`obr --mcp` 启动服务器，`API.Agent` 提供多后端工具调用循环，含预算、取消与审批机制；另内置 Ollama 本地模型接入、ONNX GPU 推理、梯度提升与时间序列库。通过 .deb/.pkg/.tgz 安装包分发，提供在线 Playground 与 LSP/DAP 开发工具。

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

- 函数经 @tool 注解声明即可作为 MCP 工具，含类型化客户端与 AgentScope 预算限制
- OllamaBackend 支持本地模型运行 Agent 循环，无需 API key
- 内置 ONNX GPU 推理、梯度提升、时间序列预测与计算机视觉库
- REPL、VSCode/Sublime/Kate 的 LSP 插件与 DAP 调试器

## 适用场景

- 把现有 Objeck 函数暴露为 MCP 工具供 Claude 等 agent 调用
- 在本地 Ollama 模型上运行带预算与取消机制的 agent 程序
- 开发 AI/ML 原型、计算机视觉与 Web 服务程序

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L1: An agentic language and runtime
> L43: - 🤖 **Agents built in**: `@tool`/`@resource`/`@prompt` declarations, `obr --mcp` servers, typed MCP clients, budget
> L242:  * **A toolkit for AI agents** &mdash; `API.Agent` is a provider-neutral tool-use loop for Claude, OpenAI, Gemini 

## 星数曲线

```mermaid
xychart-beta
    title "objeck/objeck-lang 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-05"]
    y-axis "stars" 165 --> 168
    line [166, 167, 167]
```

2026-11-22 166 → 2026-12-05 167（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b10b5b8a416d` · [字段定义](../../DATASET.md)*
