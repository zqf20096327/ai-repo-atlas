# IPADS-SAI/Mobiinfer-Android

⭐ 1,090 · C++ · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/IPADS-SAI/Mobiinfer-Android) · 组织维护 · 中文 README

**在骁龙手机 NPU 上本地运行 35B 级 MoE 大模型的 Android 推理引擎**

MobiInfer-Android 是端侧 AI 推理引擎及配套 Android 应用，引入 Qualcomm Hexagon NPU 后端，在骁龙手机上运行大规模 MoE 与多模态模型（文本对话、视觉问答、文生图）。关键机制包括：专家权重外置闪存按需流式加载进 HTP、跨层预取专家调度、DFlash2/DSpark 投机采样、弹性专家缓存与自适应 DMA 防掉帧。限制：目前仅支持第四代至第六代骁龙芯片的安卓手机，主线模型权重约 24.8 GB，需预留相应存储空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Qwen4-35B-A3B 等 35B-A3B 级 MoE 模型在手机 Hexagon NPU 上运行
- 多模态：视觉+文本对话（Qwen3.5/Qwen3-VL/MiniCPM-V）与 MOSS-Image 端侧文生图
- v0.5.10 起提供手机端多模态 LLM API 服务
- 提供 Android APK 安装包与源码，App 内一键下载模型并校验 SHA256

## 适用场景

- 在骁龙手机上离线运行 35B 级大模型进行文字/图文对话
- 在手机上本地生成图像（MOSS-Image 文生图）
- 将手机端模型作为本地 API 服务使用

## 场景标签

`推理引擎` `图像生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L4: **在手机上本地运行 35B 级 MoE 大模型**
> L40: MobiInfer-Android 引入完整的 **Qualcomm Hexagon NPU 后端**，在骁龙手机上打通**端侧大 MoE 模型**完整路径（专家预取调度、DFlash2 / DSpark 投机采样与**弹性专家缓
> L42: 仓库提供Android 应用安装包和源码（`Android-App/`），安装后即可在手机上直接使用。

## 星数曲线

```mermaid
xychart-beta
    title "IPADS-SAI/Mobiinfer-Android 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 879 --> 1109
    line [898, 987, 1090]
```

2026-12-23 898 → 2026-12-25 1,090（+192）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5669e4a1a4df` · [字段定义](../../DATASET.md)*
