# jjang-ai/jangq

⭐ 234 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/jjang-ai/jangq) · [官网](https://jangq.ai/) · 个人维护

**Apple Silicon 与 CUDA GPU 上的 LLM 混合精度量化工具包**

JANG 提供量化工具链、文件格式族与参考运行时，用于在 Apple Silicon（MLX/Metal）和 NVIDIA CUDA GPU 上转换并运行 dense、MoE、VLM、Omni 及投机解码模型。核心机制包括逐张量混合精度（sub-2-bit trellis 与 Hadamard 码本至 8-bit/MXFP8）、零拷贝 mmap 加载 safetensors、校准与转换 CLI（jang convert/calibrate/plan），以及发布前的 bundle 校验脚本。通过 pip 安装，另提供 macOS SwiftUI 应用 JANG Studio。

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

- 8 种量化格式族（Affine/Hadamard/TurboQuant/Trellis 等），sub-2-bit 至 8-bit 混合精度
- 支持 dense、MoE、VLM、Omni 与 MTP/DFlash/DSpark 投机解码架构的转换与校准
- 提供 CLI 工具链与 macOS 原生 SwiftUI 应用 JANG Studio
- 含 bundle 校验脚本（重构审计、能力验证、sidecar 泄漏扫描）

## 适用场景

- 在 Mac Apple Silicon 上量化并本地运行大模型
- 将 HuggingFace 模型转换为 JANG 格式发布
- 对 MoE 模型做低比特混合精度压缩

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L19: **JANG** is an open quantization toolkit, file format family, and reference runtime collection for running frontier
> L23: > **App Support:** MLX Studio and vMLX support JANG, JANGTQ, JANGH, JANGT, and JANGHT natively. You can also run mo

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2cf80e225712` · [字段定义](../../DATASET.md)*
