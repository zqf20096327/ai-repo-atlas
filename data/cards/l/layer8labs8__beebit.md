# layer8labs8/beebit

⭐ 29 · Rust · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/layer8labs8/beebit) · 个人维护

**给本地/离线用户：单文件零依赖的纯 Rust GGUF LLM 推理引擎**

以纯 Rust 标准库实现的 GGUF 推理引擎，无外部 crate，发布约 1.8 MB 单二进制（Windows/Linux/macOS）。内置桌面应用、TUI、CLI、OpenAI/Ollama 兼容 HTTP API、MCP server 与 C 共享库。支持 0.5B–8B 模型、Q4–Q8 量化与 BitNet 1.58-bit（I2_S）、MoE 模型及超 RAM 时的磁盘 expert 流式读取，提供 KV 8-bit、可变上下文长度、embeddings、tool calling。基准对比 llama.cpp/Ollama/bitnet.cpp 并附可复现报告；macOS 目前仅 CPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ~1.8 MB 单二进制、0 外部 crate、无运行时安装
- 内置桌面应用、TUI、OpenAI/Ollama 兼容 API、MCP server、C DLL 五种接口
- 原生支持 BitNet I2_S 1.58-bit 量化与 Qwen3/Qwen2-MoE 模型
- 模型超出 RAM 时自动磁盘流式加载 expert（附缓存）

## 适用场景

- 在笔记本 CPU 上完全离线运行 0.5B–8B 的 GGUF 模型
- 给已有工具提供 OpenAI/Ollama 兼容的本地推理 API
- 通过 MCP server 将本地模型接入 agent 工作流
- 在 C/C++ 项目里通过共享库嵌入本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **A ~1.8 MB single-file, zero-dependency GGUF LLM inference engine in pure Rust.**
> L7: Run local LLMs (0.5B–8B & BitNet 1.58-bit) with a built-in **Desktop App**, **Terminal UI**, **OpenAI/Ollama HTTP AP
> L29: |**Built-in interfaces**|**Desktop App** (`beebit app` or double-click `.exe`), **TUI** (`beebit tui`), **CLI**, **

## 星数曲线

```mermaid
xychart-beta
    title "layer8labs8/beebit 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4 --> 31
    line [6, 13, 26, 28, 29]
```

2026-12-18 6 → 2026-12-23 29（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `b538fa028c29` · [字段定义](../../DATASET.md)*
