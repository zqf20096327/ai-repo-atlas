# charlie12345/vLLM-AMD

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/charlie12345/vLLM-AMD) · 个人维护

**面向 AMD Strix/Gorgon Halo 的 vLLM 插件推理引擎**

以 out-of-tree 插件形式为 vLLM 增加 AMD RDNA 3.5（gfx1151，Ryzen AI Max+ 395/495）支持：提供 wave32 HIP/WMMA 内核、多种量化格式（NVFP4/MXFP4/FP8/AWQ/GPTQ/MLX 4-bit）的解码与 prefill 内核，以及双机 USB4/Thunderbolt 张量并行（TP=2）与 USB4 直连权重加载。内置 DSpark/DFly2/MTP/EAGLE3 投机解码。README 给出硬件参考配置、已实测模型清单与基准数据。运行需 ROCm 10.2/PyTorch 与 vLLM 0.34+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双机 USB4（4 条流）TP=2 张量并行与 USB4-host 权重直载
- RDNA 3.5 wave32 手写 HIP/WMMA 内核：GEMV、fused MoE、grouped-GEMM prefill
- 支持 NVFP4/MXFP4/FP8/MXFP8/INT8/AWQ/GPTQ/MLX 4-bit 等量化格式
- 内置 DSpark、DFly2、MTP、EAGLE3 投机解码

## 适用场景

- 在 Strix Halo 迷你主机上本地运行 100B+ 参数 MoE 模型
- 用两台 395/495 机器通过 USB4 组成双机推理节点
- 为 RDNA 3.5 APU 上的 vLLM 部署补充量化内核与投机解码

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: An out-of-tree **vLLM plugin for AMD Gorgon Halo & Strix Halo (`gfx1151`, Radeon 8065S / 8060S)** that turns a singl
> L5: Stock vLLM assumes CDNA data-center GPUs (`gfx942`/`gfx950`, wave64, AITER/CK) on ROCm and has no consumer dual-USB4

## 星数曲线

```mermaid
xychart-beta
    title "charlie12345/vLLM-AMD 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-23", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 15
    line [5, 6, 8, 10, 11, 13, 14, 14]
```

2026-12-04 5 → 2027-01-02 14（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `71ebab7b665d` · [字段定义](../../DATASET.md)*
