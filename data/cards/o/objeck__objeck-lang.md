# objeck/objeck-lang

⭐ 168 · C++ · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/objeck/objeck-lang) · [官网](https://objeck.org) · 个人维护

**带内置 AI/MCP 库与 JIT VM 的通用编程语言**

Objeck 是自带编译器（obc）与运行时（obr）的通用编程语言，JIT 编译面向 AMD64/ARM64。语言特性含类、泛型、闭包、线程与反射；标准库覆盖 HTTP/1.1-3、WebSocket 等网络能力。AI 相关部分以内置库形式提供：@tool 声明可将函数暴露为 MCP 服务器供 Claude 等客户端调用，含 Agent 循环、预算与审批机制、RAG 工具包、Hugging Face 模型下载库及 Ollama 本地模型接入。提供 Windows .msi/.pkg、Linux .deb/.tgz 安装包与浏览器 Playground。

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

- @tool/@resource/@prompt 声明 + obr --mcp 构建 MCP 服务器，类型即 schema
- 统一接口调用 Claude、OpenAI、Gemini、Ollama，本地模型无需 API key
- 内置 ML、NLP、OpenCV、ONNX Runtime、人脸识别、Phi-3 本地模型库
- REPL、LSP 插件（VSCode/Sublime/Kate）、DAP 调试器

## 适用场景

- 把自己的函数暴露为 MCP 工具给 AI 助手调用
- 用 Ollama 在本机跑聊天模型并记录/重放调用
- 在自己文档上构建带出处的 RAG 问答
- 计算机视觉与 ML 原型开发

## 场景标签

`RAG` `人脸识别` · 领域:知识与检索

## 证据(README 行号)

> L22: Objeck is a general-purpose programming language with its own compiler and runtime. You write a program in a `.obs`
> L29: Objeck can give AI assistants your own code to use, through MCP (Model Context Protocol). A function is a tool, a p
> L52: - 🏠 **Local or hosted models**: Ollama (no key), Anthropic, OpenAI, Gemini, ONNX, OpenCV — no third-party packages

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `4618b956f0e9` · [字段定义](../../DATASET.md)*
