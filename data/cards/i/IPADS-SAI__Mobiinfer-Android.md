# IPADS-SAI/Mobiinfer-Android

⭐ 1,197 · C++ · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/IPADS-SAI/Mobiinfer-Android) · 组织维护 · 中文 README

**在骁龙手机 Hexagon NPU 上本地运行 35B 级 MoE 模型的 Android 推理引擎**

面向 Android 的端侧 AI 推理引擎，提供 APK 安装包与源码，在骁龙手机上通过 Qualcomm Hexagon NPU 后端运行大规模 MoE 与多模态模型。关键机制包括专家权重外置闪存与流式加载、跨层预取专家调度、DFlash2/DSpark 投机采样、响应系统内存压力的弹性专家缓存（约 10 ms 释放 GB 级内存）以及 HTP tiled 专家打包工具链。限制：目前仅支持第四至第六代骁龙（8 Elite/Gen5/Gen6）安卓手机，默认模型权重约 24.8 GB，商用需另行签订商业协议。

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

- 完整的 Qualcomm Hexagon NPU 后端，端侧运行 35B-A3B 级 MoE 模型
- 专家预取调度、DFlash2/DSpark 投机采样与弹性专家缓存机制
- 支持文本对话、视觉多模态（Qwen3-VL、MiniCPM-V）与文生图（MOSS-Image）
- App 内模型管理、一键下载与 SHA256 校验，从 ModelScope 拉取整包

## 适用场景

- 在没有网络的手机上离线运行本地大模型对话
- 在手机上对图片提问或本地 OCR 识别
- 在骁龙手机上端侧生成图片

## 场景标签

`推理引擎` `图像生成` `多模态` `OCR` · 领域:内容生成

## 证据(README 行号)

> L6: **在手机上本地运行 35B 级 MoE 大模型**
> L43: MobiInfer-Android 引入完整的 **Qualcomm Hexagon NPU 后端**，在骁龙手机上打通**端侧大 MoE 模型**完整路径（专家预取调度、DFlash2 / DSpark 投机采样与**弹性专家缓
> L45: 仓库提供Android 应用安装包和源码（`Android-App/`），安装后即可在手机上直接使用。

## 星数曲线

```mermaid
xychart-beta
    title "IPADS-SAI/Mobiinfer-Android 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 869 --> 1226
    line [898, 987, 1090, 1148, 1197]
```

2026-12-23 898 → 2026-12-27 1,197（+299）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b397ab214259` · [字段定义](../../DATASET.md)*
