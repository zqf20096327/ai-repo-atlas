# IPADS-SAI/Mobiinfer-Android

⭐ 1,447 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/IPADS-SAI/Mobiinfer-Android) · 组织维护 · 中文 README

**在骁龙手机 NPU 上本地运行 35B 级 MoE 大模型的 Android 推理引擎**

Android 端侧推理引擎与应用，提供 APK 安装包和源码，在骁龙 Hexagon NPU 上运行大规模 MoE 与多模态模型。关键机制包括专家权重外置闪存按需流式加载进 HTP、跨层专家预取调度、DFlash2/DSpark 投机采样、随系统内存压力实时缩放的弹性专家缓存，以及输出 HTP tiled 布局的专家打包工具链。应用内管理模型下载（ModelScope 来源，SHA256 校验）。限制：Hexagon NPU 路径仅支持骁龙 8 Elite 系列；天玑设备走 Vulkan/CPU 实验性路径；商用须另行签订商业协议。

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

- 端侧运行 Qwen4-35B-A3B 等大 MoE 模型，专家权重外置闪存流式加载进 HTP
- DFlash2/DSpark 投机采样与弹性专家缓存（约 10 ms 释放 GB 级内存）
- 支持文本、视觉输入与 MOSS-Image 端侧文生图，上下文最高 128K
- 提供手机多模态 LLM API 服务与全双工音视频通话

## 适用场景

- 在骁龙手机上离线运行 35B 级 MoE 大模型对话
- 在手机端进行看图问答与文生图
- 将手机上的多模态模型作为本地 API 服务使用

## 场景标签

`推理引擎` `图像生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L6: **在手机上本地运行 35B 级 MoE 大模型**
> L47: MobiInfer-Android 引入完整的 **Qualcomm Hexagon NPU 后端**，在骁龙手机上打通**端侧大 MoE 模型**完整路径（专家预取调度、DFlash2 / DSpark 投机采样与**弹性专家缓
> L49: 仓库提供Android 应用安装包和源码（`Android-App/`），安装后即可在手机上直接使用。

## 星数曲线

```mermaid
xychart-beta
    title "IPADS-SAI/Mobiinfer-Android 星数(近 7 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 844 --> 1501
    line [898, 987, 1090, 1148, 1197, 1260, 1447]
```

2026-12-23 898 → 2026-12-31 1,447（+549）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0dda0ccc7284` · [字段定义](../../DATASET.md)*
