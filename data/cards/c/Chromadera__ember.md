# Chromadera/ember

⭐ 7 · C++ · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/Chromadera/ember) · 个人维护

**AMD RDNA GPU 上运行 Qwen 模型的推理引擎**

以 C++20/HIP 实现的推理引擎，面向 Qwen4-35B-A3B 与 Qwen3.8-Flash-Next 模型，运行于 AMD RDNA 3/3.5/4 GPU。提供 GGUF 与 FITQ 两种权重格式读取、GPU+CPU 混合显存管理、推测解码（MTP/DFlash2）、多模态视觉输入，并通过 ember-server 提供 OpenAI 与 Anthropic 兼容的 SSE API、连续批处理与内嵌 Web 控制台。需 ROCm 7.2+ 与 CMake 源码编译；README 声明非 Qwen/RadixArk 官方发布，当前为 0.2.0-beta 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单次编译覆盖 RDNA 3/3.5/4 三代 GPU（gfx1100/gfx1150/gfx1200 系列）
- 支持 19 种量化类型的 GGUF 与 FITQ v1.0 容器格式
- GPU+CPU 混合推理：LFU 专家缓存、host 冷存储、WSL2 HostTiered 探测
- ember-server 提供 OpenAI/Anthropic 兼容 SSE API 与内嵌仪表盘

## 适用场景

- 在 AMD RX 7000/9000 系显卡上本地运行 Qwen 模型推理
- 为 16GB/24GB 显存卡规划 GPU+CPU 混合部署
- 搭建兼容 OpenAI 接口的本地推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **A C++20/HIP inference engine for `Qwen4-35B-A3B` and `Qwen3.8-Flash-Next` (`qwen4exp`) on AMD RDNA 3, RDNA 3.5, an
> L21: - **Production Serving & Embedded Web UI (`ember-server`):** Continuous batching scheduler with strict FIFO admissi
> L26: - **GPU:** AMD Radeon RX 7000 series (RDNA 3), RX 9000 series (RDNA 4), or Ryzen AI Max / Strix Point / Strix Halo 

## 星数曲线

```mermaid
xychart-beta
    title "Chromadera/ember 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 2 --> 8
    line [3, 6, 7, 7]
```

2026-12-18 3 → 2026-12-24 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ec14b4548381` · [字段定义](../../DATASET.md)*
