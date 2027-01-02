# the-kaitchup/kaiLLM

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/the-kaitchup/kaiLLM) · [官网](https://kaitchup.substack.com) · 组织维护 · 中文 README

**面向 NVIDIA GPU 的低位量化 GGUF/kaiPTQ 模型推理引擎**

基于 vLLM 批处理、复用部分 llama.cpp/ggml 组件的实验性推理引擎，在 NVIDIA GPU 上运行 GGUF 与 kaiPTQ 低位量化模型，暴露 OpenAI 兼容 API。覆盖从 6 GB RTX 3050 到 RTX PRO 6000、DGX Spark 的多代 GPU 架构（Turing sm_75 至 Blackwell sm_120），提供 MTP 投机解码、CPU expert offload、`--consensus` 并行解码、`install.sh`/`install.ps1` 安装脚本与各 GPU 基准表。实验性项目，Windows 支持为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 vLLM 构建并暴露 OpenAI 兼容 API
- 支持 GGUF 与 kaiPTQ ITQ 低位量化格式运行
- 覆盖 RTX 3050 至 RTX PRO 6000/DGX Spark 的 GPU 范围
- 提供 MTP 投机解码、CPU-RAM expert offload 与张量并行

## 适用场景

- 在低显存消费级 GPU 上运行量化 LLM
- 用 OpenAI 兼容 API 在本地部署 GGUF 模型
- 在多代 NVIDIA GPU 上对比量化模型推理速度

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L7: kaiLLM is an experimental inference engine for GGUF and kaiPTQ models on
> L9: inference, and exposes an OpenAI-compatible API.
> L183: I focused mainly on GPU coverage. Speed optimizations are ongoing. If you

## 星数曲线

```mermaid
xychart-beta
    title "the-kaitchup/kaiLLM 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 22 --> 36
    line [23, 24, 27, 28, 29, 30, 31, 33, 34, 35, 35]
```

2026-12-05 23 → 2027-01-02 35（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `feda1e704171` · [字段定义](../../DATASET.md)*
