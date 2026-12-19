# AmaLS367/AmaFloat

⭐ 41 · Cuda · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/AmaLS367/AmaFloat) · 个人维护

**LLM BF16 权重无损压缩编解码器与 CUDA 推理运行时**

用纯 Rust 与 CUDA 实现的无损 BF16 权重压缩编解码器及推理运行时：按指数实际所需位数编码权重，压缩至约 67% 原始大小，SHA-256 往返位级一致，无需校准数据。权重在 VRAM 中保持压缩态，在 GEMV kernel 寄存器内即时解码。支持作为 mistral.rs 的 ISQ 编解码器（--isq amaf）接入，覆盖 Qwen、Llama、Gemma、LFM3 等架构；另有独立 persistent megakernel（--hz）。核心编解码器 amafloat-core 零依赖。Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BF16 权重压缩至约 67%，SHA-256 位级一致，零校准数据、零量化误差
- 独立 persistent megakernel 支持 Huffman 编码权重驻留 VRAM 解码
- 作为 mistral.rs ISQ 编解码器 drop-in 集成（--isq amaf）
- 支持 CUDA（sm_75+）、CPU、Vulkan 后端，Metal 已实现未实测

## 适用场景

- 在 4 GB 显存 GPU 上运行放不进 BF16 的模型
- 降低 LLM 服务部署的权重显存与内存占用
- 为 mistral.rs 用户开启 --isq amaf 压缩推理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L33: **AmaFloat** is a lossless compression codec and CUDA inference runtime for BF16 LLM weights written in pure Rust a
> L40: - 🧩 **Drop-in `mistral.rs` ISQ codec (`--isq amaf`).** Integrated as `QuantMethod` / `IsqType::AmaFloat` so every `

## 星数曲线

```mermaid
xychart-beta
    title "AmaLS367/AmaFloat 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 15 --> 43
    line [17, 20, 22, 28, 34, 35, 40, 41]
```

2026-12-10 17 → 2026-12-19 41（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `8ca9be1a1ecc` · [字段定义](../../DATASET.md)*
