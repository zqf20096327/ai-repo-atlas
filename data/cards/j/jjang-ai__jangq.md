# jjang-ai/jangq

⭐ 234 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/jjang-ai/jangq) · [官网](https://jangq.ai/) · 个人维护

**面向 Apple Silicon 的 LLM 量化工具包与格式族**

JANG 是开源量化工具包、文件格式族与参考运行时集合，提供 JANG/JANGTQ/JANGH/JANGT/JANGHT 等多种 MLX 原生量化格式，覆盖 dense、MoE、VLM、Omni 及投机解码模型。核心机制包括逐张量混合精度（亚 2-bit trellis 到 8-bit）、Hadamard 码本、校准与 GPTQ 流水线、对齐 safetensors 打包与零拷贝 mmap 加载。通过 pip 安装 Python 工具链，另有 macOS SwiftUI 应用 JANG Studio；推理需配合 vMLX、MLX Studio 等兼容运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种量化格式族（Affine/Hadamard/TurboQuant/Trellis 等）共享统一打包契约
- 支持 dense、MoE、VLM、Omni 与 MTP/DFlash/DSpark 投机解码架构
- 提供 CLI 校准、转换、审计与验证流水线及 macOS 图形应用 JANG Studio
- 针对 Apple Silicon（MLX/Metal）与 NVIDIA CUDA GPU

## 适用场景

- 在 Mac 上把 HuggingFace 模型转换为低比特量化格式并运行推理
- 对超大 MoE 模型做字节预算内的混合精度分配
- 为自研运行时集成 JANG 量化格式

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L19: **JANG** is an open quantization toolkit, file format family, and reference runtime collection for running frontier
> L23: > **App Support:** MLX Studio and vMLX support JANG, JANGTQ, JANGH, JANGT, and JANGHT natively. You can also run mo
> L46: ├── jang-tools/                  # Python package (`jang`): CLI, converters, calibrators, allocators, stampers

## 星数曲线

```mermaid
xychart-beta
    title "jjang-ai/jangq 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-15", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 231 --> 235
    line [233, 234, 233, 232, 234, 233, 232, 233, 234, 234]
```

2026-12-02 233 → 2026-12-31 234（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `692d5201d6d2` · [字段定义](../../DATASET.md)*
