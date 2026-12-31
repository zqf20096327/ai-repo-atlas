# objeck/objeck-lang

⭐ 168 · C++ · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/objeck/objeck-lang) · [官网](https://objeck.org) · 个人维护

**带内置 AI/Agent/MCP 运行时的通用编程语言与 JIT VM**

Objeck 是自带编译器（obc）与运行时（obr）的通用面向对象/函数式语言，JIT 编译到 AMD64/ARM64。语言层面内置 Agent 与 MCP 支持：@tool/@resource/@prompt 声明即可把函数暴露为工具、程序作为 MCP 服务器，配套 typed 客户端、预算/取消/审批、Actor 与遥测。标准库含 LLM 调用（Claude/OpenAI/Gemini/Ollama）、RAG、ML/NLP/OpenCV/ONNX、人脸识别、本地 Phi-3 模型，以及网络（HTTP/1-3、WebSocket）、SQL 查询等。提供 Windows/macOS 安装包、Linux deb/tgz 及浏览器 Playground。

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

- @tool 注解声明工具，程序经 obr --mcp 即为 MCP 服务器
- 统一接口调用 Claude、OpenAI、Gemini 与本地 Ollama（无 key）
- 内置 RAG、ML、NLP、OpenCV、ONNX 与 Phi-3 本地模型库
- JIT 编译，跨 Linux/macOS/Windows（x64 与 ARM64，含树莓派）

## 适用场景

- 把自己的函数暴露给 Claude 等 AI 助手调用
- 在自己电脑上无 key 运行本地聊天模型并构建 Agent
- AI/ML 原型、计算机视觉与实时应用开发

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
    x-axis ["2026-12-02", "2026-12-09", "2026-12-31"]
    y-axis "stars" 166 --> 169
    line [167, 168, 168]
```

2026-12-02 167 → 2026-12-31 168（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `18b9622e86d9` · [字段定义](../../DATASET.md)*
