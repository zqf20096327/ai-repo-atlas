# objeck/objeck-lang

⭐ 168 · C++ · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/objeck/objeck-lang) · [官网](https://objeck.org) · 个人维护

**内置 MCP 与本地模型库的通用编程语言和 JIT 运行时**

Objeck 是自带编译器与运行时的通用编程语言：`.obs` 源码经 `obc` 编译、`obr` 运行，JIT 编译覆盖 AMD64/ARM64。语言特性含类、泛型、闭包、线程；标准库覆盖 HTTP/1.1–3、WebSocket、JSON/XML/CSV 与内存数据 SQL 查询。面向 AI 开发：`@tool` 注释将函数声明为 MCP 工具，程序以 `obr --mcp` 作为 MCP 服务器运行，可对接 Claude Code/Claude Desktop 等 MCP 客户端；另内置 Ollama/Anthropic/OpenAI/Gemini 调用库、RAG 工具包与 ONNX/OpenCV 推理库。经 .msi/.pkg/.deb/.tgz 安装，另提供浏览器 Playground。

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

- `@tool` 注释即可将函数声明为 MCP 工具，程序作为 MCP 服务器运行（`obr --mcp`）
- 内置调用 Ollama/Anthropic/OpenAI/Gemini 的库及 RAG 工具包、LLM 评估库
- JIT 编译运行时，覆盖 x64/ARM64 含树莓派 4+
- 标准库含 ONNX 推理、OpenCV 视觉、NLP、机器学习与 Phi-3 本地模型库

## 适用场景

- 把自己的代码以 MCP 工具形式提供给 Claude 等 AI 助手调用
- 在本地无账号无 key 运行聊天模型并构建带预算与审批的 Agent
- 编写跨平台的网络服务、Web 服务器与数据处理程序
- 用内置库做图像处理、人脸识别或游戏搜索 AI

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L20: Objeck is a general-purpose programming language with its own compiler and runtime. You write a program in a `.obs`
> L27: Objeck can give AI assistants your own code to use, through MCP (Model Context Protocol). A function is a tool, a p
> L50: - 🏠 **Local or hosted models**: Ollama (no key), Anthropic, OpenAI, Gemini, ONNX, OpenCV — no third-party packages

## 星数曲线

```mermaid
xychart-beta
    title "objeck/objeck-lang 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-09", "2026-12-28"]
    y-axis "stars" 166 --> 169
    line [167, 168, 168]
```

2026-11-29 167 → 2026-12-28 168（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `4563f5621c78` · [字段定义](../../DATASET.md)*
