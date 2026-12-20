# Lishu-Technologies/WarpBit

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/Lishu-Technologies/WarpBit) · [官网](https://github.lishudijun.com) · 组织维护

**面向消费级 GPU 的超低比特量化推理内核与 vLLM 插件**

提供 2.5-bit Trellis、4.125-bit Hadamard INT4 等零查找表寄存器级 CUDA/ROCm/Triton 内核，以 vLLM 插件形式提供 LLM 与扩散模型（Diffusers/ComfyUI）低比特推理；附 28 个免校准预量化检查点、384 字节密钥码本机制、分层 KV 上下文（Tier-0/1/2，NVMe 溢出）与 MTP 投机解码。README 声称 v0.6 量化器闭源，基准主要在 RTX 3060 12GB 上测得，并注明小样本评测置信区间较宽。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- H4 / 256S 双管线 / 1024S 三条内核路线，覆盖 1.25–4.125 bit/weight 有效码率
- WarpInf-F2 分层 KV：GPU 池 + Pinned-RAM/NVMe 溢出，README 称支持 1M–10M+ 上下文
- 原生 MTP 投机解码与 CUDA Graph，附原始遥测 JSON
- 免校准（data-free）预量化检查点 28 个

## 适用场景

- 在 8–24GB 消费级显卡上以 vLLM 运行低比特量化大模型
- 长上下文场景下压缩 KV 缓存并溢出到内存/NVMe
- 为扩散图像/视频模型（Diffusers/ComfyUI）加载低比特权重

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **100% Native Zero-Distillation Register-Level CUDA, AMD ROCm/HIP & Triton Kernels for LLMs (vLLM), 1-Bit MoE + MTP,
> L25: **WarpBit v0.6** is a **Cross-Platform (NVIDIA CUDA + AMD ROCm/HIP + Hygon DCU) Data-Free QTIP-Style TCQ & H4 Regis

## 星数曲线

```mermaid
xychart-beta
    title "Lishu-Technologies/WarpBit 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `1ebf51d6f69b` · [字段定义](../../DATASET.md)*
