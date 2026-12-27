# ApatheticMioz/glimmer-forge

⭐ 17 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ApatheticMioz/glimmer-forge) · 个人维护

**在 RTX 3090 上本地运行 Muse Glimmer 1.5 30B 的 Rust+CUDA 推理引擎**

单二进制推理引擎，针对 Meta Muse Glimmer 1.5 30B 与单张 24 GB RTX 3090（sm_86）定制，不依赖 llama.cpp/Python/PyTorch 运行时。提供三套 GGUF 配置：1M Q4_K、2M MixedIq、Abliterated+LoRA，内置 DFlash-2 投机解码、16-token Radix KV 缓存、按需 ViT-G/14 视觉、运行时多 LoRA 加载，对外暴露 OpenAI 与 Anthropic 流式 HTTP API。提供 Windows 预编译二进制与源码构建路径，README 明确 Windows 11 + CUDA 13.1 已验证，原生 Linux GPU 服务未测量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制推理引擎，零 llama.cpp/Python/PyTorch 运行时依赖
- 三种 GGUF 配置：1M Q4_K、2M MixedIq、Abliterated+运行时多 LoRA
- 同时提供 OpenAI /v1/chat/completions 与 Anthropic /v1/messages 流式 API
- DFlash-2 投机解码、Radix KV 缓存、按需 ViT-G/14 视觉编码器

## 适用场景

- 在单张 RTX 3090 上本地部署 Muse Glimmer 1.5 30B 的 HTTP 服务
- 为兼容 OpenAI/Anthropic API 的 agent 框架提供本地推理后端
- 运行 1M/2M 长上下文推理与基准测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L21: Glimmer Forge is a single-binary inference engine for **Meta Muse Glimmer 1.5 30B** with zero `llama.cpp`, Python, 
> L25: - **Supported hardware:** verified on **Windows 11 + RTX 3090 24 GB (`sm_86`) + CUDA 13.1**. WSL Ubuntu builds and 

## 星数曲线

```mermaid
xychart-beta
    title "ApatheticMioz/glimmer-forge 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 10 --> 18
    line [11, 17]
```

2026-12-26 11 → 2026-12-27 17（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b87d34ca2edf` · [字段定义](../../DATASET.md)*
