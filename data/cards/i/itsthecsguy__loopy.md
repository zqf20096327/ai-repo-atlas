# itsthecsguy/loopy

⭐ 41 · Rust · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/itsthecsguy/loopy) · 个人维护

**自托管 LLM 推理引擎：本地运行 GGUF 并提供 OpenAI/Anthropic 兼容 API**

用 Rust 编写、支持 CUDA 与 Apple Silicon Metal 的自托管 LLM 推理引擎，读取 GGUF 模型文件，提供零拷贝 mmap 权重加载、投机解码、连续批处理，以及 OpenAI 与 Anthropic 格式的 HTTP API 和内嵌 Web UI。安装途径包括 GitHub Releases 预编译包、cargo 源码构建和 Docker 镜像；Linux NVIDIA 主机源码构建需 CUDA Toolkit 12.8+，Apple Silicon 需 Xcode 命令行工具。`loopy pull` 从 Hugging Face 拉取模型并校验 SHA-256。README 中大部分篇幅为与 llama.cpp、Ollama 在 RTX 5090 及 Apple M 系列芯片上的基准对比数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 GGUF 模型，支持零拷贝 mmap 加载、投机解码与连续批处理
- 提供 OpenAI /v1/chat/completions 与 Anthropic /v1/messages 兼容 API 及内嵌 Web UI
- 预编译 tarball、cargo 源码构建、Docker 多架构镜像三种安装方式
- 模型拉取校验 GGUF 头与 SHA-256，支持 HF_TOKEN 访问受限仓库

## 适用场景

- 在自己 NVIDIA GPU 或 Apple Silicon 机器上本地运行 GGUF 模型
- 用 OpenAI 或 Anthropic SDK 指向本地推理服务做开发
- 需要带 API key 与端口绑定控制的私有推理部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Self-hosted LLM inference engine in Rust, CUDA, and Apple Silicon Metal. Runs GGUF models with zero-copy mmap weight
> L37: Prebuilt macOS Apple Silicon and Linux CUDA 12.9 tarballs with SHA-256 checksums live on GitHub Releases. Building 
> L64: `loopy serve` exposes OpenAI `/v1/chat/completions`, `/v1/completions`, `/v1/models`, Anthropic `/v1/messages`, plu

## 星数曲线

```mermaid
xychart-beta
    title "itsthecsguy/loopy 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 23 --> 42
    line [24, 38, 40, 41]
```

2026-12-16 24 → 2026-12-19 41（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `1e1ef9cce665` · [字段定义](../../DATASET.md)*
