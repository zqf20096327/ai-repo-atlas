# yuuichieguchi/Phollama

⭐ 42 · C++ · MIT · 推送 2026-12-22 · [GitHub](https://github.com/yuuichieguchi/Phollama) · 个人维护

**单二进制本地 LLM 服务器：内嵌 Web UI 与 OpenAI/Anthropic API**

以单个 C++20 可执行文件运行本地语言模型，支持浏览器聊天、终端聊天及编码 agent 连接本地 HTTP 服务器，Web UI 内嵌于二进制中，模型就绪后可离线使用。后端包含 llama.cpp（读取 GGUF、Hugging Face SafeTensors 目录、Ollama manifest）与 PHOTON 后端（运行 .phuf/.photon 格式模型）。针对内存受限的 MoE 与长上下文场景，提供流式 MoE/稠密量化、Direct-I/O 权重缓存、跨重启持久化磁盘 Radix KV 缓存等机制。macOS/Linux/Windows 提供脚本安装，另支持 Docker 与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制内嵌 Web UI，模型就绪后可离线聊天
- llama.cpp 后端读取 GGUF、SafeTensors 目录与 Ollama manifest
- 提供 OpenAI/Anthropic 兼容 API 与 MCP server、SKILL.md 目录
- 多 GPU 层/行切分，AMD ROCm/HIP、Intel Arc SYCL、Linux aarch64 CUDA 构建脚本

## 适用场景

- 在本地离线运行并对话大模型
- 为编码 agent 提供本地 HTTP 推理服务
- 在 32 GB 内存 Mac 上通过量化与缓存策略运行大体积 MoE 模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: Phollama runs language models locally from a single C++20 executable. Chat in a browser or terminal, or connect a co
> L7: The llama.cpp backend loads GGUF files, supported Hugging Face SafeTensors directories and Ollama manifests. The PHO
> L17: - **Multimodal, multi-GPU, sessions & operator workflows**: Optional `libmtmd` vision input (`--mmproj`, `--vision`

## 星数曲线

```mermaid
xychart-beta
    title "yuuichieguchi/Phollama 星数(近 10 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 45
    line [5, 6, 7, 8, 12, 15, 37, 39, 42, 42]
```

2026-12-09 5 → 2026-12-23 42（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8b736f951a2b` · [字段定义](../../DATASET.md)*
