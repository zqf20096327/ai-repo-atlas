# aigengame/BYOMocap

⭐ 37 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/aigengame/BYOMocap) · [官网](https://aigengame.xyz/byomocap/) · 个人维护 · 中文 README

**8GB 消费级 GPU 本地运行的 AI 视频转游戏 3D 动捕流水线**

面向游戏开发者的开源动捕流水线：通过虚拟动捕演员 Jet 生成关键帧锚定的慢动作 AI 视频（I2V/FLF2V/真人视频迁移三种模式），再经可插拔 3D HMR 后端（GEM-SOMA 或 FlowHMR+WiLoR）提取 3D 动作，经 Two-Bone/Foot/Weapon IK 重定向导出 glTF 2.0 游戏动画。提供 ComfyUI 节点图（Mode A）与声明式 CLI（Mode B）双模式编排，支持 8GB+ 本地 CUDA GPU 或 Colab 运行。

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

- 双源动作闭环：AI 视频源与 Mixamo/光学动捕 FBX 重定向共用同一 rig_profile 与导出契约
- 三级正交架构：编排（ComfyUI/CLI）、可插拔推理后端、计算拓扑可独立替换
- 软件定义动捕服装 Jet：35° 固定斜角、关节色带与刚性道具抑制遮挡与漂移
- MIT 许可且内置 GEM-SOMA 商用友好路径

## 适用场景

- 无动捕棚与演员，在本地 8GB GPU 上生成自定义格斗/动作游戏动画
- 将真人参考视频的动作迁移到自己的游戏角色
- 将 Mixamo FBX 素材重定向到统一角色绑定并导出 glTF

## 场景标签

`视频生成` `图像生成` `图像视频处理` `多模态` · 领域:内容生成

## 证据(README 行号)

> L3:  Open-Source AI Mocap Pipeline: From Generative Video to Game-Ready 3D Motion — Runs End-to-End on 8 GB Consumer GPU
> L22: Stop buying canned animation packs or renting optical mocap studios: direct **Jet** (our vision-engineered virtual 
> L43: - **Tier 2 · Pluggable Backends & Runtimes**: Hot-swap video engines (`tela` / `ComfyUI`), `PromptSpec` compilers, 

## 星数曲线

```mermaid
xychart-beta
    title "aigengame/BYOMocap 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 6 --> 39
    line [8, 10, 12, 16, 19, 21, 22, 24, 26, 35, 37, 37]
```

2026-12-10 8 → 2027-01-02 37（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e80ff811f451` · [字段定义](../../DATASET.md)*
