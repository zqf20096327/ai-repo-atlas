# willmav5000/ROQ

⭐ 3 · HIP · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/willmav5000/ROQ) · 个人维护

**面向 AMD ROCm 的 LLM 量化与推理引擎**

纯 C++20/HIP 编写的量化、校准与 LLM 推理引擎，专为 AMD RDNA 4（gfx1201）硬件构建，不含 CUDA 与 Python 运行时。提供自定义低比特权重/KV 编解码（1.5–6 bpw 阶梯及 2 比特以下 MoE 压缩）、多 GPU 量化与校准工具、交互式 CLI，以及连续批处理的 OpenAI 兼容 HTTP/SSE 服务。支持 16K–1M 上下文、视觉/视频/音频输入与语音输出、投机解码与工具调用，通过 `.roq` 容器自动识别模型架构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自定义低比特量化编解码家族（ROQ-FT/QT/L/MXFP4/KV 等）与校准管线 roq-calib
- 连续批处理 OpenAI 兼容 HTTP/SSE 服务与交互式 CLI
- 支持 16K–1M token 上下文与三级显存/主存放置（VRAM/GTT/staging）
- 视觉、视频、音频输入与 24 kHz 语音输出，通用媒体格式自动转换

## 适用场景

- 在 AMD RDNA 4 显卡上本地量化并运行 30B–544B 参数 MoE 模型
- 为长上下文（最高 1M token）工作负载管理显存与 KV 缓存
- 通过 OpenAI 兼容接口在本地部署多模态推理服务
- 对模型执行校准、比特分配与结构优化后产出 .roq 容器

## 场景标签

`推理引擎` `模型量化` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L5: **ROQ** is a pure C++20/HIP quantization, calibration, and LLM inference engine engineered **exclusively for AMD ROC
> L22: - **Native Continuous-Batched Speculative Decoding (`B = 1..8`, Greedy & Stochastic), Full Omni-Modality (Vision, V

## 星数曲线

```mermaid
xychart-beta
    title "willmav5000/ROQ 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4f2001ba7633` · [字段定义](../../DATASET.md)*
