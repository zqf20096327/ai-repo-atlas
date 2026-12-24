# jjang-ai/jangq

⭐ 233 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/jjang-ai/jangq) · [官网](https://jangq.ai/) · 个人维护

**面向 Apple Silicon 开发者的 LLM 量化工具包与运行时**

JANG 提供量化工具链、文件格式族与参考运行时，用于在 Apple Silicon 上通过 MLX 与 Metal 运行 dense、MoE、VLM、Omni 及投机解码模型。核心机制包括逐张量/逐单元混合精度（sub-2-bit trellis、Hadamard 码本至 8-bit/MXFP8/NVFP4）、零拷贝页对齐 safetensors mmap 加载，以及校准→分配→编码→打包→验证的量化流程。提供 Python CLI/包（jang-tools）、示例运行时与 macOS 原生转换应用 JANG Studio；平台限于 macOS Apple Silicon，以 pip 安装或本地克隆运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套仓库涵盖量化格式规范、CLI 转换工具与参考运行时
- 支持多种量化格式（JANG v2 Affine、JANGTQ、JANGH、JANGT、JANGHT、Codebook VQ、图像量化）
- 覆盖 MoE、SSM/attention 混合、多模态与 MTP/DFlash/DSpark 投机解码架构的转换管线
- 附带 macOS SwiftUI 转换应用 JANG Studio（转换、预检、验证、聊天预览、发布）

## 适用场景

- 把 HuggingFace 模型量化后在 Apple Silicon 上以 MLX/Metal 推理
- 为超低比特（1–3 bit）MoE 专家做 Hadamard/trellis 混合量化
- 量化 MTP/DFlash/DSpark 投机解码 drafter 并打包
- 通过图形向导转换模型并发布到 HuggingFace

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: **JANG** is an open quantization toolkit, file format family, and reference runtime collection for running frontier
> L46: ├── jang-tools/                  # Python package (`jang`): CLI, converters, calibrators, allocators, stampers
> L111: - **MoE & Frontier Architectures:** DeepSeek-V3 / V4 / V4.1 (MLA, SWA+CSA+HSA, mHC, Engram, DSpark), Qwen3 / Qwen3

## 星数曲线

```mermaid
xychart-beta
    title "jjang-ai/jangq 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-15", "2026-12-23", "2026-12-24"]
    y-axis "stars" 231 --> 235
    line [233, 234, 233, 232, 234, 233, 232, 233, 233]
```

2026-11-25 233 → 2026-12-24 233（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2460c6791568` · [字段定义](../../DATASET.md)*
