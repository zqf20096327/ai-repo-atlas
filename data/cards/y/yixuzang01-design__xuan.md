# yixuzang01-design/xuan

⭐ 8 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/yixuzang01-design/xuan) · 个人维护 · 中文 README

**在 AMD RDNA4 单卡上原生运行 MiniMax-H3 视频生成的 C++20/HIP 推理引擎**

为单卡 AMD Radeon AI PRO R9700 32GB（RDNA4/gfx1201）从零编写的独立、零 Python 依赖的 C++20/HIP 推理引擎，运行 MiniMax-H3 50 层 DiT 视频生成管线，覆盖文生视频+音频、参考图、首尾帧、唇同步等 5 种端到端模式。管线完整运行 34.04 GB 未剪枝 INT8 ConvRot 权重，硬性拒绝 int4/awq/gptq 量化权重；内核为手写 Wave32 v_wmma 汇编并通过硬件不变量审计。构建需 ROCm、CMake、Ninja、ffmpeg 与 safetensors 权重，仅供 gfx1201 硬件使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 零 Python 运行时：单一 LTO 原生二进制 h3_cli / h3_server / r9700_doctor
- 100% 无损管线：运行完整未剪枝 50 层 DiT，拒绝 int4/w4a8/awq/gptq 权重
- 手写 RDNA4 gfx1201 Wave32 内核并对 .co 文件做硬件不变量审计
- 分阶段 HIP VMM 显存池（hipMemCreate/hipMemMap），阶段间残余显存 0–2 MiB

## 适用场景

- 在 R9700 单卡上本地运行 MiniMax-H3 文生视频+音频生成
- 基于多张参考图生成保持角色/场景一致性的视频
- 首尾帧+关键帧引导的视频插值生成
- 外部 32kHz 配音驱动的唇同步视频生成

## 场景标签

`视频生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L3: **xuan** (*Xuan paper*, 宣纸 — traditional Chinese fine-art paper) is a standalone, zero-Python, pure native **C++20 /
> L41:  - `T2VA` (text-to-video+audio)
> L58: - AMD Radeon RDNA4 (`gfx1201`, e.g., Radeon AI PRO R9700 32GB)

## 星数曲线

```mermaid
xychart-beta
    title "yixuzang01-design/xuan 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 9
    line [3, 4, 6, 7, 8, 8]
```

2026-12-21 3 → 2027-01-02 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7dd37291575f` · [字段定义](../../DATASET.md)*
