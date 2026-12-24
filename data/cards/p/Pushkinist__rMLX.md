# Pushkinist/rMLX

⭐ 19 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Pushkinist/rMLX) · 个人维护

**面向 Apple Silicon 的单二进制 Rust MLX 本地推理服务器**

以 Rust 编写的本地 LLM 推理后端，读取 MLX 格式模型（非 GGUF），通过 OpenAI 与 Anthropic 兼容的 HTTP API 对外服务，覆盖文本生成、图像/音频输入、TTS、embeddings 与工具调用；支持多种权重与 KV cache 量化格式、投机解码和前缀缓存。依赖 Homebrew 安装的 MLX/mlx-c，仅限 M 系列 Mac（Metal）。从源码构建，提供 serve/transcribe/info/bench 等 CLI 子命令；不支持训练、LoRA 合并与模型转换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 兼容 API：chat/completions、messages、audio、embeddings、tool_calls
- 多种权重格式（bf16、affine 2–8bit、mxfp4/8、nvfp4、ternary、ParoQuant）与多种 KV 量化族
- 投机解码（MTP、DFlash、EAGLE-3）与基于块哈希的自动前缀缓存
- 多模型注册表：按需加载、空闲卸载、常驻模型上限

## 适用场景

- 在 Mac 上本地部署 MLX 格式模型，作为 OpenAI 兼容后端供客户端调用
- 本地转录音频并输出 txt/vtt/srt/json
- 用 Anthropic 兼容接口接入本地模型

## 场景标签

`推理引擎` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L16: A native, no-Python local LLM server for Apple Silicon. It serves
> L17: MLX-format models over OpenAI- and Anthropic-compatible HTTP APIs, so any
> L82: - **Apple Silicon Mac** (M-series). Metal only — no CUDA / ROCm / x86.

## 星数曲线

```mermaid
xychart-beta
    title "Pushkinist/rMLX 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-10", "2026-12-24"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-25 18 → 2026-12-24 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8d04dbc1181b` · [字段定义](../../DATASET.md)*
