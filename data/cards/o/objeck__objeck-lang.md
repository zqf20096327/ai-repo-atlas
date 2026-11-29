# objeck/objeck-lang

⭐ 167 · C++ · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/objeck/objeck-lang) · [官网](https://objeck.org) · 个人维护

**内置 Agent、MCP 与本地模型支持的编程语言及运行时**

Objeck 是面向对象与函数式编程语言，配备 JIT 编译 VM（AMD64/ARM64）、标准库与 REPL。v2026.11.4 起提供 Agent 工具链：函数经 `@tool` 文档注释声明为 MCP 工具，`obr --mcp` 直接对外提供服务，内置 `API.Agent` 工具调用循环、预算/取消/审批机制，以及经 Ollama 使用本地模型的路径。语言自带 ML、NLP、计算机视觉与 LLM 客户端库。通过 .deb/.msi/.pkg 等安装包分发，无需额外依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 函数通过 @tool/@resource/@prompt 声明即可作为 MCP 服务器提供
- API.Agent 提供供应商中立的工具调用循环，支持预算、取消与审批
- OllamaBackend 支持无 API key 的本地模型运行 agent
- 内置 ONNX GPU 推理、梯度提升与时间序列库

## 适用场景

- 用一门语言同时编写 Web 服务、ML 原型与 AI agent
- 把现有函数快速发布为 MCP 服务器供 Claude 等客户端调用
- 在本地通过 Ollama 运行 agent 而不外发数据

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L1: An agentic language and runtime
> L42: **Built for agents, and for modern development:**
> L44: - 🏠 **Local or hosted models**: Ollama (no key), Anthropic, OpenAI, Gemini, ONNX, OpenCV — no third-party packages

## 星数曲线

```mermaid
xychart-beta
    title "objeck/objeck-lang 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-29"]
    y-axis "stars" 165 --> 168
    line [166, 167, 167]
```

2026-11-22 166 → 2026-11-29 167（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c6bf48593717` · [字段定义](../../DATASET.md)*
