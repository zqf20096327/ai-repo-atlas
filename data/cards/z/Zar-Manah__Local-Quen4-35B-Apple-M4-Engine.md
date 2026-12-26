# Zar-Manah/Local-Quen4-35B-Apple-M4-Engine

⭐ 6 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Zar-Manah/Local-Quen4-35B-Apple-M4-Engine) · 个人维护

**在 16GB Apple Silicon M4/M5 上本地运行 Qwen4-35B GGUF 的推理引擎**

零依赖 C++20 编写的本地 LLM 推理引擎，针对 16 GB 统一内存 Apple Silicon 设备：将 Q4_K_M 量化的 36 GB qwen4exp GGUF 模型中约 2.25 GiB 活动骨干锁定内存，PLE 表与稀疏专家通过 NVMe mmap 按需异步流式读取，宣称零 swap。纯 CPU 执行（ARM NEON + Apple Accelerate AMX），提供交互式 chat、内置文件/命令行工具调用，以及 OpenAI 兼容的 /v1/chat/completions HTTP 服务器模式。预编译二进制仅面向 macOS ARM64；M1–M3 需改 Makefile 后自行编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- mlock 锁定活动骨干 + NVMe mmap 异步预取的零 swap 流式推理
- 零依赖 C++20 实现（ggml-free），按 GGUF 规范自实现 K 系块量化
- 提供 OpenAI 兼容 /v1/chat/completions 与 /v1/completions 服务器
- 内置 agentic 工具循环（write_file/read_file/bash）与混合前缀缓存

## 适用场景

- 在 16GB M4/M5 Mac 上本地运行 36GB 的 qwen4exp GGUF 模型
- 通过 OpenAI 兼容接口在本地接入聊天客户端
- 离线环境下带文件读写与 bash 工具的终端 agent 会话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: **The world's best engine for running `Qwen4-35B-A3B` (`qwen4exp` 35B MoE + Hyper-Connections + PLE + QSA) locally o
> L110: * `--server --host IP --port N`: OpenAI `/v1/chat/completions` and `/v1/completions` HTTP/SSE server (`--separate-
> L90: Built as a zero-dependency C++20 engine (`~540 KiB`, `ggml`-free, Python-free) tailored for Apple Silicon hybrid ex

## 星数曲线

```mermaid
xychart-beta
    title "Zar-Manah/Local-Quen4-35B-Apple-M4-Engine 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 7
    line [3, 6, 6]
```

2026-12-21 3 → 2026-12-26 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5087e0ce56d6` · [字段定义](../../DATASET.md)*
