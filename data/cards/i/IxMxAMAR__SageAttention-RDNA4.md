# IxMxAMAR/SageAttention-RDNA4

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/IxMxAMAR/SageAttention-RDNA4) · 个人维护

**给 AMD RX 9070/9070 XT 提供 SageAttention int8 注意力加速内核**

面向 AMD RDNA4（gfx1201）显卡的 sageattention 包定制构建，提供 fp16/bf16 的 HIP int8 注意力内核，Q/K/V 量化到 int8 并含 Hadamard 旋转、逐 tile K 缩放等机制；短调用回退到 PyTorch SDPA，无梯度反向传播。作为 drop-in 包替换，ComfyUI 通过 --use-sage-attention 开关使用，另提供 fp8_scaled 检查点的节点与 fp8 线性层。Windows 提供预编译 wheel，Linux 需从源码构建，仅支持特定 PyTorch ROCm 版本组合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HIP int8 注意力内核，支持 fp16 与 bf16，含因果模式
- 短调用自动回退 PyTorch SDPA，运行时无需编译、默认路径不导入 Triton
- 提供 fp8_linear 层与 ComfyUI fp8_scaled 检查点节点
- NaN/Inf 传播行为与 SDPA 一致，无 32 位序列长度限制

## 适用场景

- 在 RX 9070/9070 XT 上通过 ComfyUI 加速图像生成采样
- 为 RDNA4 显卡上的扩散模型推理替换注意力实现
- 在 Linux 上从源码为 gfx1201 构建量化注意力内核

## 场景标签

`图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L3: Quantized attention for AMD Radeon RX 9070 / RX 9070 XT (RDNA4, `gfx1201`) on Windows, and on Linux
> L4: when built from source. It is a drop-in build of the `sageattention` package: ComfyUI users get it
> L184: - Windows 10/11, Python 3.12

## 星数曲线

```mermaid
xychart-beta
    title "IxMxAMAR/SageAttention-RDNA4 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-09", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 14 --> 21
    line [15, 16, 17, 18, 19, 20, 20]
```

2026-11-24 15 → 2026-12-23 20（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `13d1ac4ead4e` · [字段定义](../../DATASET.md)*
