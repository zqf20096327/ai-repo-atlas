# inSeas0n/SphereLUT

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/inSeas0n/SphereLUT) · [官网](https://jordanendres.com/spherelut) · 个人维护

**面向 LLM 推理的免反量化 K(4) 查表 C++20 运行时**

提供免反量化的格原生 LLM 架构、QAT 流水线与零 Python 的 C++20 独立推理运行时，支持 CUDA sm_89（NVRTC）、Zen 5 AVX-512 与可移植标量三条执行路径，通过每 token 查表求值 Kerdock K(4) 权重，权重无浮点乘法。v2.0.0 增加 SpecGrammarLUT：Qwen2.5-7B 5x K(4) 搭配 0.5B 草稿模型的投机解码、Canonical-BPE DFA 掩码与 CRANE 推理，附 20 个 Lean 4 形式化证明、ChatML/OpenAI 风格 HTTP 服务示例与 HuggingFace 检查点。作者为独立研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零浮点权重乘法的 K(4) 查表推理，免反量化
- CUDA sm_89 NVRTC / Zen 5 AVX-512 / 可移植标量三种执行路径
- v2 投机解码配 Canonical-BPE 约束解码输出结构化 JSON
- 20 个 Lean 4.36.0 形式化证明与 Z3 验证

## 适用场景

- 在消费级 GPU/CPU 上运行 K(4) 量化后的 Qwen2.5 模型推理
- 需要结构化 JSON 严格输出的推理任务
- 复现基准测试或审阅 Lean 4 形式化证明

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L14: **SphereLUT** is a dequantization-free lattice-native LLM architecture, QAT pipeline, and standalone zero-Python C+
> L33: # 1. Build standalone zero-Python C++20 runtime (or download prebuilt binaries from v2.0.0 Release)

## 星数曲线

```mermaid
xychart-beta
    title "inSeas0n/SphereLUT 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-25"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-17 4 → 2026-12-25 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `6a05a9fb6054` · [字段定义](../../DATASET.md)*
