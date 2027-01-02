# jaseyou/tela-rocm

⭐ 38 · C++ · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/jaseyou/tela-rocm) · 个人维护 · 中文 README

**面向 AMD RDNA 3/4 GPU 的视频/图像生成推理引擎 ROCm 移植版**

上游 sfumato-ai/tela 的社区 AMD ROCm/HIP 移植，跟踪 v0.6.1 版本并保留自有扩展。为 MiniMax-H3、Qwen-Image 2.1、Krea 2、Ideogram 4.6-dev 等模型提供免 Python 的 C++20/HIP 单二进制推理，支持视频/音频/图像生成、RelayVSR 与 SeedVR2 超分、SelfLift 3D 上采样，并提供 OpenAI 兼容的 tela serve 服务。针对 RDNA 3/4 实现原生 v_wmma W4A8/INT8 内核、Spark 稀疏注意力、零 NCCL 双卡 TP=2 与显存预算控制。目标用户为持有 AMD RDNA 3/4 显卡的生成模型使用者。许可证为 BUSL-1.1（年收入/融资低于 100 万美元时免费商用）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免 Python 的 C++20/HIP 单二进制推理引擎，含 ROCm 兼容层
- RDNA 3/4 原生 v_wmma W4A8/INT8 内核与 Spark 稀疏注意力
- 零 NCCL 双 GPU MiniMax-H3 DiT TP=2 与 40 Hz latent 链接
- OpenAI 兼容的 tela serve 服务与多图像引擎家族

## 适用场景

- 在 7900 XTX / RX 9060 XT / R9700 上本地生成视频与图像
- 无 NCCL 环境下用两张 AMD 卡跑 DiT TP=2 推理
- 用 RelayVSR/SeedVR2 做视频超分与 SelfLift 3D 上采样

## 场景标签

`图像生成` `视频生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L6:  Bare-metal C++20 / HIP inference engine for MiniMax-H3 video/audio/stills (with Spectral Tracing, 3.26× native RDNA
> L19: > **Unofficial Community Port & Licensing:** `tela-rocm` is an independent community AMD ROCm / HIP port tracking u
> L57:  - Zero-Python C++20 / HIP single binary with a self-contained ROCm compatibility layer (`native/compat/rocm/`).

## 星数曲线

```mermaid
xychart-beta
    title "jaseyou/tela-rocm 星数(近 14 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 39
    line [5, 7, 11, 14, 16, 17, 18, 20, 22, 24, 31, 33, 36, 36]
```

2026-12-18 5 → 2027-01-02 36（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `66d682e01c7a` · [字段定义](../../DATASET.md)*
