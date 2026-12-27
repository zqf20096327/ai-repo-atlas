# objeck/objeck-lang

⭐ 168 · C++ · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/objeck/objeck-lang) · [官网](https://objeck.org) · 组织维护

**带内置 AI/MCP 能力的通用编程语言与 JIT 运行时**

Objeck 是一门通用编程语言，使用 .obs 源文件经 obc 编译、obr 运行，VM 对 AMD64/ARM64 做 JIT 编译。语言本体之外，运行时内置面向 agent 的能力：@tool/@resource/@prompt 声明将函数暴露为工具、程序作为 MCP 服务器运行、支持预算/取消/审批的 agent 循环；标准库提供 OpenAI、Gemini、Anthropic、Ollama、ONNX Runtime、OpenCV、NLP、机器学习等库。安装方式为 Windows .msi、macOS .pkg、Linux .deb/.tgz，另提供浏览器 Playground。部分绑定（SDL2、GTK 3 等）依赖系统库。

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

- @tool 声明即可将函数作为 MCP 工具暴露，obr --mcp 运行 MCP 服务器
- 标准库内置 Ollama（无需 key）、OpenAI、Gemini、Anthropic、ONNX 模型运行
- JIT 编译 VM，覆盖 Linux/macOS/Windows 的 x64 与 ARM64（含树莓派）
- REPL、LSP 插件（VSCode/Sublime/Kate）与 DAP 调试器

## 适用场景

- 让 AI 助手通过 MCP 调用自己写的 Objeck 函数
- 在本地用 Ollama 或 ONNX 运行聊天/视觉模型做原型
- 编写 HTTP 服务、游戏 AI（Minimax/MCTS）等常规程序

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L20: Objeck is a general-purpose programming language with its own compiler and runtime. You write a program in a `.obs`
> L44: Serve it to Claude Code, Claude Desktop or any MCP client with `obr --mcp tool.obe`. Then call servers through type
> L49: - 🤖 **Agents built in** (programs where an AI model calls your code): `@tool`/`@resource`/`@prompt` declarations, `

## 星数曲线

```mermaid
xychart-beta
    title "objeck/objeck-lang 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-27"]
    y-axis "stars" 166 --> 169
    line [167, 168, 168]
```

2026-11-28 167 → 2026-12-27 168（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d5cb55d09ef3` · [字段定义](../../DATASET.md)*
