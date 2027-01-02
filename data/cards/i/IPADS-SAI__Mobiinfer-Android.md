# IPADS-SAI/Mobiinfer-Android

⭐ 1,539 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/IPADS-SAI/Mobiinfer-Android) · 组织维护 · 中文 README

**在骁龙手机 NPU 上本地运行 35B 级 MoE 大模型的 Android 推理引擎**

提供 Android 应用（APK 与源码），在骁龙手机上通过 Qualcomm Hexagon NPU 后端运行大规模 MoE 与多模态模型，支持 Qwen4-35B-A3B、Qwen3.5-35B-A3B、MiniCPM-V、MOSS-Image 文生图等。关键机制包括专家权重外置闪存与流式加载、预取专家调度、DFlash2/DSpark 投机采样、弹性专家缓存（内存承压时约 10 ms 回收 GB 级专家池）。联发科天玑为实验性支持，走 Vulkan GPU 或 CPU；NPU 路径限骁龙 8 Elite 系列。基于 llama.cpp 等组件构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Hexagon NPU 后端支持骁龙 8 Elite/Gen 5/Gen 6，联发科天玑实验性走 Vulkan/CPU
- 端侧大 MoE 专家卸载：专家权重外置闪存、按需流式加载进 HTP
- DFlash2/DSpark 投机采样与弹性专家缓存、自适应 DMA 防掉帧
- 支持文本对话、视觉输入与 MOSS-Image 端侧文生图

## 适用场景

- 在骁龙旗舰手机上离线运行 35B 级 MoE 大模型对话
- 用支持视觉输入的模型附图提问或识别图片文字
- 在手机端侧生成图像海报
- 同一台手机边推理边玩游戏（分屏并发）

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L45: MobiInfer-Android 引入完整的 **Qualcomm Hexagon NPU 后端**，在骁龙手机上打通**端侧大 MoE 模型**完整路径（专家预取调度、DFlash2 / DSpark 投机采样与**弹性专家缓
> L90: |**Qwen4-35B-A3B**（Q2_K / Q3_K Compact / Q4_0）|35B 总参 / 3B 激活|~25.0G / ~28.4G / ~32.8G|默认主线模型， 支持1M 上下文，Dflash2|

## 星数曲线

```mermaid
xychart-beta
    title "IPADS-SAI/Mobiinfer-Android 星数(近 9 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 839 --> 1551
    line [898, 987, 1090, 1148, 1197, 1260, 1447, 1492, 1492]
```

2026-12-23 898 → 2027-01-02 1,492（+594）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5e387d79b08e` · [字段定义](../../DATASET.md)*
