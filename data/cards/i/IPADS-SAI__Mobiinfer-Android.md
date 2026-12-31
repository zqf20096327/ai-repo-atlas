# IPADS-SAI/Mobiinfer-Android

⭐ 1,447 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/IPADS-SAI/Mobiinfer-Android) · 组织维护 · 中文 README

**在骁龙手机 Hexagon NPU 上本地运行 35B 级 MoE 大模型的 Android 推理引擎**

提供 Android App 安装包与源码（Android-App/），在手机端本地推理大 MoE 与多模态模型：专家权重外置闪存并按需流式加载进 HTP、预取专家调度、DFlash2/DSpark 投机采样、弹性专家缓存（响应 Android 内存压力缩容/扩容）。支持 NPU/GPU/CPU 三后端，NPU 路径要求骁龙 8 Elite 系列芯片；联发科天玑为实验性支持。模型从 ModelScope 下载并做 SHA256 校验，遵循 Apache 2.0 并附商用附加条款。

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

- 完整 Qualcomm Hexagon NPU 后端，端侧运行 35B-A3B 级 MoE
- 专家预取调度与外置闪存流式加载（HTP tiled 布局打包工具链）
- 弹性专家缓存：约 10 ms 回收 GB 级专家池，输出逐位一致
- 支持多模态（Qwen3-VL/MiniCPM-V）与 MOSS-Image 端侧文生图

## 适用场景

- 在没有云端的手机上离线运行 35B 级 MoE 对话模型
- 带图提问的多模态本地推理
- 手机端侧文生图
- 与其他 App 并行推理时不掉帧的本地 LLM 服务

## 场景标签

`推理引擎` `多模态` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L42: > 用骁龙手机 Hexagon NPU 跑 35B-A3B 级 MoE；
> L44: MobiInfer-Android 引入完整的 **Qualcomm Hexagon NPU 后端**，在骁龙手机上打通**端侧大 MoE 模型**完整路径（专家预取调度、DFlash2 / DSpark 投机采样与**弹性专家缓
> L46: 仓库提供Android 应用安装包和源码（`Android-App/`），安装后即可在手机上直接使用。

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `667cdae01906` · [字段定义](../../DATASET.md)*
