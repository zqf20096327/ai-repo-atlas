# layer8labs8/beebit

⭐ 26 · Rust · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/layer8labs8/beebit) · 个人维护

**单文件零依赖的 Rust GGUF 本地 LLM 推理引擎**

纯 Rust 编写的 ~1.7 MB 单文件 GGUF 推理引擎，0 个外部 crate，内置桌面应用、终端 TUI、CLI、OpenAI/Ollama 兼容 HTTP API、MCP Server 与 C 共享库。支持 0.5B–8B 模型与 BitNet 1.58-bit 原生量化格式（Q4_0 至 Q8_0、I2_S），可从内置目录或 HuggingFace 拉取模型（含 SHA-256 校验与断点续传）。CPU 走 SIMD 运行时分发，可选 OpenCL GPU offload；macOS 目前仅 NEON 无 Metal。发布二进制附 SHA256 与构建来源证明，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 0 外部 crate 的单文件二进制，Windows/Linux/macOS 预构建包无需安装器
- 内置桌面 App、TUI、OpenAI/Ollama 兼容 API、MCP Server、C DLL 五种接口
- 原生支持 BitNet I2_S (1.58-bit) 量化，无需单独 fork
- 可选 OpenCL 1.2 GPU offload 与 CPU/Scalar 回退

## 适用场景

- 在笔记本 CPU 上离线运行小型 LLM 聊天
- 给已有工具提供 OpenAI/Ollama 兼容的本地推理 API
- 为应用嵌入 C 共享库形式的本地推理能力
- 连接 MCP 工具链进行本地模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **A ~1.7 MB single-file, zero-dependency GGUF LLM inference engine in pure Rust.**
> L7: Run local LLMs (0.5B–8B & BitNet 1.58-bit) with a built-in **Desktop App**, **Terminal UI**, **OpenAI/Ollama HTTP AP
> L29: |**Built-in interfaces**|**Desktop App** (`beebit app` or double-click `.exe`), **TUI** (`beebit tui`), **CLI**, **

## 星数曲线

```mermaid
xychart-beta
    title "layer8labs8/beebit 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 4 --> 28
    line [6, 13, 26]
```

2026-12-18 6 → 2026-12-21 26（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `52636c5400f7` · [字段定义](../../DATASET.md)*
