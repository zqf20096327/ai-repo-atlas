# jyjeanne/crustly

⭐ 30 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/jyjeanne/crustly) · [官网](https://crates.io/crates/crustly) · 个人维护

**Rust 编写的终端 AI 编码助手，支持本地 LLM**

终端内运行的 AI 编码助手：读取代码、编辑文件、执行命令，风险操作前请求批准。支持本地模型（Ollama 原生 API、llama.cpp 进程内加载 .gguf、Strata/LM Studio 等 OpenAI 兼容端点）与云 API（Anthropic、OpenAI、Gemini、Azure、Qwen）。针对本地模型的小上下文窗口提供工具裁剪与消息压缩，支持 /ask、/code、计划模式、自动验证与 /git undo。以预编译二进制、Cargo 或源码方式分发；项目自述尚在开发中、未达生产可用，macOS 无预编译包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地模型优先：Ollama 原生 API、llama.cpp 进程内加载 .gguf、模型下载与切换不离开终端
- 每个工具调用一行实时展示，写入前显示 diff，审批不可误触
- 小上下文适配：低于 32,768 tokens 时只发送 7 个核心工具并压缩旧消息
- 28 个内置工具，并支持通过 MCP 服务器扩展

## 适用场景

- 在终端里用本地模型完成代码问答与文件编辑
- 离线或隐私敏感环境下运行编码代理
- 为本地小上下文模型配置专用工具集与压缩策略

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A fast AI coding assistant for your terminal, written in Rust.
> L23: Crustly reads your code, edits files and runs commands from a chat in your
> L29: - **Local models are first-class:** small context windows, slow generation and downloads are all handled.

## 星数曲线

```mermaid
xychart-beta
    title "jyjeanne/crustly 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-21", "2026-12-23", "2027-01-02"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-12-04 28 → 2027-01-02 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `50cde831c49e` · [字段定义](../../DATASET.md)*
