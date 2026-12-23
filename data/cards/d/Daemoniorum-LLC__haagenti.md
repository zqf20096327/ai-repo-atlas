# Daemoniorum-LLC/haagenti

⭐ 24 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/Daemoniorum-LLC/haagenti) · 组织维护

**让消费级 GPU 运行 70B 模型推理的 Rust 压缩库**

纯 Rust 编写的压缩库，通用压缩覆盖 LZ4/Zstd/Brotli/Deflate，并针对神经网络权重设计 HCT 张量压缩格式：通过全息渐进式编码、基于重要性的压缩评分、CUDA 端原生解压、跨模型权重去重与推测执行，使大参数模型可在单张 24GB 显存卡上加载推理。通过 Cargo feature 提供分层功能包，另有 Sigil 语言迁移切片与 wasm 运行测试。CUDA/WebGPU 加速属可选 feature，非必需依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 通用压缩库：LZ4/Zstd/Brotli/Deflate，SIMD（AVX2/AVX-512/NEON）与流式 API，支持 no_std
- HCT 张量压缩格式：DCT 谱编码 + 逐块 INT4 量化 + 推理时按需渐进重建权重
- CUDA kernel 在 GPU 端解压，支持 WebGPU 浏览器内推理（可选 feature）
- README 声称在 24GB VRAM 单卡上运行 70B 模型推理

## 适用场景

- 在单张消费级 GPU 上加载运行大参数语言模型
- 对模型权重做压缩存储与按需加载
- Rust 项目中集成通用压缩（实时流式/通用/Web 静态内容）

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **Frontier AI inference on consumer hardware.**
> L5: Haagenti is a pure Rust compression library that enables 70B+ parameter model inference on a single consumer GPU. Na
> L106: 1. **Inference-First**: Optimized for neural network weight compression and GPU decompression

## 星数曲线

```mermaid
xychart-beta
    title "Daemoniorum-LLC/haagenti 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-20", "2026-12-23"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-24 23 → 2026-12-23 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `d36221bf91c4` · [字段定义](../../DATASET.md)*
