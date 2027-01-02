# oy-ai/konyok

⭐ 819 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/oy-ai/konyok) · [官网](https://oy-ai.dev/) · 个人维护

**面向 Apple Silicon Mac 的本地 LLM 推理引擎**

用 Rust 编写的本地大模型推理引擎，面向搭载 Apple silicon 的 Mac，通过 install.sh 脚本或源码 cargo build 安装。提供 OpenAI 兼容服务器（chat/completions/embeddings/流式/JSON schema），支持从 Hugging Face、Ollama 或 URL 拉取 GGUF 与 safetensors 模型，内置连续批处理、prompt 缓存、MTP 草稿与 LoRA 微调，模型/格式/采样器以插件形式组织。README 附与 llama.cpp 1.2.0 在 64 并发请求下的吞吐对比表。目前仅支持 macOS on Apple silicon，Vulkan、CUDA 与 Windows/Linux 为进行中或实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容服务器：chat、completions、embeddings、流式与 JSON schema
- 支持并发请求、prompt 缓存与 MTP 草稿（Metal 上默认开启）
- 从 Hugging Face、Ollama 或 URL 拉取模型，读取 GGUF 与 safetensors
- 模型、格式与采样器为插件，新架构可从 YAML 文件起步

## 适用场景

- 在 Mac 本地跑 OpenAI 兼容的 LLM 推理服务
- 用本地模型接入编码工具等客户端
- 高并发场景下本地批量出 token

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: A local LLM engine in Rust. Built for Macs.
> L62: - OpenAI-compatible server with chat, completions, embeddings, streaming and JSON schema.
> L74: - macOS on Apple silicon is the only supported platform. Vulkan, CUDA and Windows are work in progress. The builds 

## 星数曲线

```mermaid
xychart-beta
    title "oy-ai/konyok 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 897
    line [13, 804, 812, 817, 817]
```

2026-12-28 13 → 2027-01-02 817（+804）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `aa26433f332c` · [字段定义](../../DATASET.md)*
