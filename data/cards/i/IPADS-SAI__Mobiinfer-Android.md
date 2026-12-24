# IPADS-SAI/Mobiinfer-Android

⭐ 987 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/IPADS-SAI/Mobiinfer-Android) · 组织维护 · 中文 README

**在骁龙手机 Hexagon NPU 上本地运行 35B 级 MoE 大模型的 Android 推理引擎**

面向 Android 端侧的 AI 推理引擎与应用，提供 APK 安装包和源码（Android-App/），支持在搭载骁龙 8 Elite 系列芯片的手机上本地运行 Qwen 系列 35B-A3B 等 MoE 模型与多模态模型。核心机制包括专家权重外置闪存流式加载进 HTP、跨层专家预取调度、DFlash2/DSpark 投机采样、弹性专家缓存（约 10 ms 回收 GB 级内存）与自适应 DMA 防掉帧。支持文生图（MOSS-Image）、多模态输入，并提供手机端多模态 LLM API 服务。限制：目前仅支持第四代至第六代骁龙芯片的安卓手机。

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

- Qualcomm Hexagon NPU 后端，端侧运行 35B-A3B 级 MoE 模型
- 专家外置闪存流式加载 + 预取调度 + DFlash2/DSpark 投机采样
- 弹性专家缓存与自适应 DMA 节流，支持与游戏分屏并发推理
- 支持视觉+文本多模态模型与 MOSS-Image 端侧文生图

## 适用场景

- 在骁龙旗舰手机上离线运行 35B 级大模型对话
- 手机端侧多模态识图问答与文生图
- 在低内存档位手机上以瘦身配置运行大模型

## 场景标签

`推理引擎` `图像生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L4: **在手机上本地运行 35B 级 MoE 大模型**
> L37: > 用骁龙手机 Hexagon NPU 跑 35B-A3B 级 MoE；
> L41: 仓库提供Android 应用安装包和源码（`Android-App/`），安装后即可在手机上直接使用。

## 星数曲线

```mermaid
xychart-beta
    title "IPADS-SAI/Mobiinfer-Android 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 890 --> 995
    line [898, 987]
```

2026-12-23 898 → 2026-12-24 987（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9d9369811bc6` · [字段定义](../../DATASET.md)*
