# turboderp-org/exllamav3

⭐ 1,981 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/turboderp-org/exllamav3) · 个人维护

**消费级 GPU 本地运行 LLM 的量化推理库**

面向消费级 GPU（NVIDIA/CUDA、AMD/ROCm）的本地 LLM 量化与推理库，提供 EXL3（基于 QTIP）量化与 2–8 位缓存量化，支持张量并行/专家并行推理、CPU 卸载（AVX2/AVX512）以在有限显存下运行大型 MoE 模型，以及连续生成、动态批处理、投机解码与多模态。通过 Transformers 插件接入 HF 模型，并经 TabbyAPI 提供 OpenAI 兼容 API。提供预编译 wheel、PyPI 与源码安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- EXL3（基于 QTIP）量化与 2–8 位缓存量化
- 张量并行/专家并行推理，支持 CPU 卸载运行大型 MoE 模型
- 连续生成、动态批处理、投机解码、多模态支持
- 支持数十种 HF 模型架构，附量化转换脚本与 CLI 聊天示例

## 适用场景

- 在本地消费级 GPU 上量化并运行 LLM
- 显存有限时通过 CPU 卸载运行大型 MoE 模型
- 通过 TabbyAPI 搭建 OpenAI 兼容的本地推理接口

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: ExLlamaV3 is an inference library for running local LLMs on modern consumer GPUs (NVIDIA with CUDA, AMD with ROCm), 
> L7: - **Quantization** - EXL3, based on QTIP, plus 2–8 bit cache quantization.
> L10: - **Generation** - Continuous, dynamic batching, speculative decoding, multimodal support.

## 星数曲线

```mermaid
xychart-beta
    title "turboderp-org/exllamav3 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 1942 --> 1984
    line [1945, 1957, 1973, 1981]
```

2026-12-09 1,945 → 2026-12-13 1,981（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `5b75faf7b729` · [字段定义](../../DATASET.md)*
