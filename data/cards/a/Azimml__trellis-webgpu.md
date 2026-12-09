# Azimml/trellis-webgpu

⭐ 13 · Python · MIT · 推送 2026-11-19 · [GitHub](https://github.com/Azimml/trellis-webgpu) · 个人维护

**把 3-bit trellis 量化 8B 模型解码搬进浏览器 WebGPU 的推理实现**

对 trellis-coded quantization（QTIP/EXL3 所用方法）做独立重实现，并把解码器移植到 WebGPU/WGSL，使 Qwen3-8B、1.7B、SmolLM2-135M 三个规模的 3-bit 模型可在浏览器中完成完整前向推理，无需服务器与 CUDA。提供量化、评测、导出打包权重、无头验证脚本，量化权重发布在 Hugging Face Hub。实测 8B 模型权重 2.9 GB，可在 4 GB GPU（RTX 3050、Chrome）上生成文本；当前解码 kernel 以正确性为先，尚未做吞吐优化，路线图包含 Metal 与 NEON 内核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TCQ encode→decode→inference 全流程的独立重实现，解码器移植到 WebGPU/WGSL
- 3-bit 量化在 WikiText-2 困惑度上与 fp16 保持约 1.15× 倍率（Qwen3-8B: 10.34 vs 9.02）
- 8B 模型（2.9 GB 权重）在 4 GB GPU 的 Chrome 中完成完整生成
- 提供 tokenizer 逐位一致、逐 kernel 与 NumPy 对齐、logits 与 PyTorch 对比等多级验证脚本

## 适用场景

- 在没有 NVIDIA GPU 的设备上于浏览器中本地运行量化后的 LLM
- 验证 trellis 编码量化解码在非 CUDA 目标上的数值正确性
- 为 WebGPU/Metal 等前端复用打包好的 3-bit 浏览器可读权重

## 场景标签

`模型量化` `推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: **The first trellis-coded LLM quantization decoder that runs outside CUDA — an 8B model executing its full forward p
> L13: This project reimplements the full **encode → decode → inference** pipeline from scratch and ports the decoder to *
> L94: # open http://localhost:8000/index.html in a WebGPU browser (Chrome/Edge 113+).

## 星数曲线

```mermaid
xychart-beta
    title "Azimml/trellis-webgpu 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09"]
    y-axis "stars" 10 --> 14
    line [11, 13, 13]
```

2026-12-04 11 → 2026-12-09 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `1d7c91953a8b` · [字段定义](../../DATASET.md)*
