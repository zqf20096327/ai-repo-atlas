# rohitrppatil9188/ferrous-llm

⭐ 146 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/rohitrppatil9188/ferrous-llm) · 个人维护

**面向低显存 NVIDIA GPU 的本地 GGUF 推理引擎**

用 Rust 从零编写的本地 LLM 推理引擎，零外部 crate，自带 CUDA 内核。通过 VRAM、系统内存、NVMe SSD 三级内存机制将 MoE 模型权重分层放置，按需读取专家权重，从而在 4 GB 显存笔记本上运行超过内存总量的模型。提供 CLI（chat/run/bench）与本地服务器，暴露 OpenAI 兼容与 Anthropic Messages 端点，支持流式输出、tool calling 与前缀缓存；支持 13 种模型架构和 23 种 GGUF 量化格式。Windows 提供可执行文件，Linux 需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级内存机制（VRAM/RAM/NVMe）按需运行 MoE 专家，无需整体加载模型
- 零外部 Rust crate，自带自定义 CUDA 内核，无需 PyTorch 或 CUDA Toolkit
- 本地服务器提供 OpenAI 兼容与 Anthropic Messages 端点，支持流式输出与 tool calling
- 支持 13 种架构、23 种 GGUF 量化，并有自适应 KV 缓存与前缀复用

## 适用场景

- 在低显存笔记本上运行超过显存和内存总量的 GGUF 模型
- 为 OpenCode 等编码客户端提供本地推理后端
- 通过 OpenAI 兼容 API 把本地模型接入自己的应用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: FerrousLLM is a **custom inference engine built from scratch in Rust** for low-VRAM laptops running Windows or Linux
> L29: **Load a model once and use it from your own apps and coding tools.** Start `ferrous-llm serve` and point an OpenAI
> L33: - **Stream replies.** Use OpenAI-compatible Chat Completions, raw Completions or stateless Responses. The server al

## 星数曲线

```mermaid
xychart-beta
    title "rohitrppatil9188/ferrous-llm 星数(近 14 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 114
    line [3, 12, 19, 26, 37, 54, 61, 64, 69, 71, 73, 75, 104, 104]
```

2026-12-18 3 → 2027-01-02 104（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c77e76ea7824` · [字段定义](../../DATASET.md)*
