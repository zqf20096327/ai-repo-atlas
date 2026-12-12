# objeck/objeck-lang

⭐ 168 · C++ · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/objeck/objeck-lang) · [官网](https://objeck.org) · 个人维护

**内置 Agent/MCP/本地模型支持的面向对象编程语言与 JIT 运行时**

一种面向对象与函数式编程语言，配套 JIT 编译的 VM（AMD64/ARM64）。语言层面提供 @tool/@resource/@prompt 声明、MCP 服务器与客户端、agent 语法与预算/取消/审批机制；标准库内置机器学习（含 CSR 矩阵、LogisticRegression、CNN 库）、NLP、计算机视觉与 LLM 接入（Ollama、Anthropic、OpenAI、Gemini、ONNX）。提供 REPL、LSP、DAP 调试器与在线 playground。安装为各平台二进制包，无需第三方包依赖。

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

- 函数经 @tool 文档注释声明即成为 MCP 工具，obr --mcp 直接提供服务
- API.Agent 提供供应商中立的工具调用循环，支持预算、取消与审批
- 内置机器学习/CNN/NLP/计算机视觉库及 Ollama 本地模型接入（无需 key）
- JIT 编译运行时，覆盖 Linux/macOS/Windows 的 x64 与 ARM64（含 Raspberry Pi）

## 适用场景

- 编写可直接对接 MCP 客户端（如 Claude Desktop）的工具服务
- 在语言内直接调用本地模型构建 agent 程序
- 机器学习原型与计算机视觉应用开发
- HTTP 网络服务与实时应用开发

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L1: An agentic language and runtime
> L2: Tools, agents, MCP and local models are built in. Object-oriented, functional and fast.
> L43: - 🤖 **Agents built in**: `@tool`/`@resource`/`@prompt` declarations, `obr --mcp` servers, typed MCP clients, budget

## 星数曲线

```mermaid
xychart-beta
    title "objeck/objeck-lang 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-09", "2026-12-12"]
    y-axis "stars" 165 --> 169
    line [166, 167, 168, 168]
```

2026-11-22 166 → 2026-12-12 168（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `7384f3424e84` · [字段定义](../../DATASET.md)*
