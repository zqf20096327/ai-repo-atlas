# ApatheticMioz/glimmer-forge

⭐ 44 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ApatheticMioz/glimmer-forge) · 个人维护

**单卡 RTX 3090 上运行 Muse Glimmer 1.5 30B 的 Rust CUDA 推理引擎**

以单个 Rust 编译二进制加载 GGUF 权重，在 24 GB RTX 3090（sm_86）上服务 Muse Glimmer 1.5 30B，提供三套 Profile（1M/2M KV 池、abliterated+LoRA），内置 DFlash-2 投机解码、fused LoRA 多适配器与 ViT-G/14 视觉输入。对外提供 OpenAI 与 Anthropic 风格的 HTTP/SSE 接口、工具调用解析、reasoning_effort 与 logprobs 支持。Windows 预编译版本经 GitHub Actions 构建并附带构建来源证明，运行需 CUDA 13.1 运行时（或下载 DLL 包）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制加载 GGUF，1M/2M 统一 KV 池与三套 Profile
- 原生 OpenAI 与 Anthropic 双协议 HTTP/SSE 服务接口
- DFlash-2 投机解码、fused LoRA 多适配器、ViT-G/14 视觉输入
- 预编译版本带 SHA256 校验与 GitHub 构建来源证明

## 适用场景

- 在单张 RTX 3090 上本地部署 30B 模型进行长上下文推理
- 用 OpenAI/Anthropic 兼容接口接入现有客户端工具链
- 运行时切换 LoRA 适配器服务 abliterated 模型
- 并发长上下文服务场景下控制显存与主机内存占用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: Glimmer Forge is a native Rust + `sm_86` CUDA inference engine for Meta Muse Glimmer 1.5 30B on a single 24 GB RTX 
> L19: Glimmer Forge is a native Rust + `sm_86` CUDA inference engine for Meta Muse Glimmer 1.5 30B on a single 24 GB RTX 
> L149: The OpenAI and Anthropic streaming APIs, ATEM tool-call parsing, and the 16-token CoW Radix cache run in this sing

## 星数曲线

```mermaid
xychart-beta
    title "ApatheticMioz/glimmer-forge 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 8 --> 47
    line [11, 17, 21, 29, 38, 44]
```

2026-12-26 11 → 2027-01-01 44（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6262eb806101` · [字段定义](../../DATASET.md)*
