# itsthecsguy/loopy

⭐ 70 · Rust · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/itsthecsguy/loopy) · 个人维护

**自托管本地 LLM 推理引擎，支持 Metal/CUDA 与 OpenAI 兼容 API**

用 Rust 编写的自托管 LLM 推理引擎，在 Apple Silicon（Metal/MLX）和 NVIDIA GPU（CUDA）上本地运行 GGUF 模型。提供终端聊天（loopy run）、带 Web UI 的服务器（loopy serve）和 HTTP API，暴露 OpenAI 与 Anthropic 两种 Base URL 供客户端接入；内置模型清单（Gemma/Inkling/Qwen 等内置名）可直接 pull，也接受任意 GGUF 路径。默认仅绑定本机，对外绑定需设置 LOOPY_API_KEY。需 Rust 1.88+ 从源码构建，Linux 需 NVIDIA 驱动与 CUDA Toolkit 12.8+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Apple Silicon Metal 与 NVIDIA CUDA 两种后端运行 GGUF 模型
- 同时提供 OpenAI 与 Anthropic 两种 API Base URL
- 终端聊天与带 Web UI 的本地服务器两种使用方式
- 内置模型名可直接 pull，也可传入任意 GGUF 路径

## 适用场景

- 在本地机器上自托管运行 GGUF 语言模型
- 通过 OpenAI/Anthropic 兼容端点接入现有客户端
- 在终端进行无服务器的命令行聊天

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Run GGUF language models locally on Apple Silicon Macs or Linux machines with NVIDIA GPUs. Chat in a terminal or bro
> L44: Install Rust 1.88 or newer. On Apple Silicon, install Xcode Command Line Tools. On Linux, install the NVIDIA driver
> L99: |OpenAI|`http://127.0.0.1:8080/v1`|

## 星数曲线

```mermaid
xychart-beta
    title "itsthecsguy/loopy 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 20 --> 74
    line [24, 38, 40, 41, 42, 68, 70]
```

2026-12-16 24 → 2026-12-22 70（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0068bfcc2c64` · [字段定义](../../DATASET.md)*
