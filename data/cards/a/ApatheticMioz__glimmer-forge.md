# ApatheticMioz/glimmer-forge

⭐ 21 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ApatheticMioz/glimmer-forge) · 个人维护

**在单张 RTX 3090 上运行 Muse Glimmer 1.5 30B 的本地推理引擎**

以 Rust + CUDA 编写的单二进制推理引擎，加载 GGUF 权重，针对 Muse Glimmer 1.5 30B 模型在单张 RTX 3090（sm_86）上提供 1M/2M 统一 KV 池、运行时多 LoRA、ViT-G/14 视觉输入与 DFlash-2 投机解码。对外提供 OpenAI 与 Anthropic 格式的 HTTP/SSE 接口，并附带 bench、spec-bench、selftest 等 CLI 子命令。README 含大量在固定硬件条件下的吞吐、TTFT 与内存对比基准表，Windows 提供经 attestation 签名的预编译发行包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 加载标准 GGUF 权重，支持 1M/2M 统一 KV 池与运行时多 LoRA 适配器
- 提供 OpenAI /v1/chat/completions 与 Anthropic /v1/messages 两种 HTTP/SSE 接口
- 内置 bench、spec-bench、selftest、vision-test 等 CLI 子命令与 CPU-vs-GPU 校验
- 预编译 Windows 发行包带 SHA256 校验与 GitHub build-provenance attestation

## 适用场景

- 在单张 RTX 3090 上本地部署 Muse Glimmer 1.5 30B 并通过 OpenAI 兼容接口调用
- 需要超长上下文（最高 2M token）的推理服务场景
- 本地运行带图像输入与工具调用的 agent 服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: Glimmer Forge is the #1 best all-around and most resource-efficient engine for Meta Muse Glimmer 1.5 30B on a singl
> L154: |POST /v1/chat/completions|OpenAI chat completions (SSE or non-streaming, tools, base64 images, logprobs, reasonin
> L147: `glimmer-forge serve` binds 127.0.0.1:18020 by default with a 64 MiB request body limit.

## 星数曲线

```mermaid
xychart-beta
    title "ApatheticMioz/glimmer-forge 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 10 --> 22
    line [11, 17, 21]
```

2026-12-26 11 → 2026-12-28 21（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a49c8a8a7344` · [字段定义](../../DATASET.md)*
