# aigengame/BYOMocap

⭐ 24 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/aigengame/BYOMocap) · [官网](https://aigengame.xyz/byomocap/) · 个人维护 · 中文 README

**游戏开发者的本地 AI 视频转 3D 动捕管线：8 GB GPU 可跑**

开源动作捕捉管线：从生成式视频（虚拟演员 Jet 的关键帧 I2V/FLF2V，或真人视频运动迁移 Ref2VA）经 3D HMR 提取（GEM-SOMA 或 FlowHMR+WiLoR）到 Blender glTF 2.0 游戏动画导出，含 FBX/Mixamo 重定向与动作质量门校验。双模式编排：ComfyUI 节点图或声明式 CLI。MIT 许可，README 称可在 8 GB 消费级 CUDA GPU 上分钟级端到端运行，另支持 Colab。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 虚拟演员 Jet（35° 固定机位、关节色带、刚体道具）用于工程化生成可提取的视频
- 双模式编排：ComfyUI 可视化节点图与声明式 CLI 共享同一套契约
- 可插拔后端：视频引擎（tela/ComfyUI）与 3D HMR 提取器（GEM-SOMA / FlowHMR+WiLoR）可热替换
- 双源运动输入：AI 视频（Source A）与 Mixamo/光学动捕 FBX（Source B），统一重定向到同一 rig

## 适用场景

- 不用动捕服与摄影棚，为游戏角色生成本地 3D 动作动画
- 把真人参考视频的动作迁移到自己的游戏角色上
- 将 Mixamo FBX 素材批量重定向到自定义 rig 并通过质量校验

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3:  Open-Source AI Mocap Pipeline: From Generative Video to Game-Ready 3D Motion — Runs End-to-End on 8 GB Consumer GPU
> L35: - **Tier 1 · Dual-Mode Orchestration**: Run **Mode A (ComfyUI visual node graph)** or **Mode B (declarative modular

## 星数曲线

```mermaid
xychart-beta
    title "aigengame/BYOMocap 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 7 --> 25
    line [8, 10, 12, 16, 19, 21, 22, 24]
```

2026-12-10 8 → 2026-12-27 24（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c5d8bc1339d3` · [字段定义](../../DATASET.md)*
