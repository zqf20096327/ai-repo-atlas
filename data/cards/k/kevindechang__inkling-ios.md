# kevindechang/inkling-ios

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/kevindechang/inkling-ios) · [官网](https://huggingface.co/kevinexus/Inkling-2-FlashPin-26B-GGUF) · 个人维护

**让 26B MoE 大模型在 iPhone 15 Pro 上 CPU 端本地推理**

提供针对 llama.cpp 的补丁、量化 GGUF 权重与 iOS CLI 运行器，使一个 26.4B 参数、128 专家的 MoE 模型在 iPhone 15 Pro 上纯 CPU 推理：每层 top-40 热专家固定驻留 RAM，冷专家从闪存流式读取，Metal 关闭。附带 KL 扫描、蒸馏训练、CECAR 路由优化与评测脚本。README 明确这是速度演示而非完整助手，且非 App Store 应用：构建需 Xcode、付费 Apple 开发者签名与增大内存限制的 entitlement。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 补丁版 llama.cpp 支持热专家驻留 RAM、冷专家从闪存流式加载
- 混合 Q2/Q4 GGUF 与 ARM64 i8mm 内核，纯 CPU 推理（Metal 关闭）
- 提供 1-pass top-4 蒸馏、CECAR 路由优化与 KL 扫描等训练/量化脚本
- 发布 iPhone 15 Pro 实测数据：22.46 tok/s 中位数、约 4.3 GB 峰值内存

## 适用场景

- 在 iPhone 15 Pro 上复现 26B MoE 的本地 CPU 推理基准
- 研究端侧 MoE 专家卸载（expert offloading）机制
- 基于公开评测套件评估蒸馏后模型的推理速度与质量

## 场景标签

`推理引擎` `模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: A 26.4B-parameter MoE (128 experts/layer, 24 blocks), a 1-pass top-4 distill of `thinkingmachines/TML-d24-varloop-re
> L43: - This is not an App Store app. `ios/` is a CLI systems benchmark harness. Building and sideloading on a physical i
> L49: 2. **Hot-40 pinning:** top-40 experts per layer stay in RAM; cold experts 40-127 stream from flash.

## 星数曲线

```mermaid
xychart-beta
    title "kevindechang/inkling-ios 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `fa72df88073d` · [字段定义](../../DATASET.md)*
