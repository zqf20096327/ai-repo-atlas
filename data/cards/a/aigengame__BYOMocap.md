# aigengame/BYOMocap

⭐ 22 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/aigengame/BYOMocap) · [官网](https://aigengame.xyz/byomocap/) · 个人维护 · 中文 README

**给游戏开发者的生成式视频转 3D 动作捕捉管线**

无动捕服/摄影棚的动捕替代管线：用虚拟演员 Jet 生成关键帧锚定的 AI 视频（I2V 单段或 FLF2V 两段拼接），经 SPAN 超分辨率与可插拔 3D HMR 后端（商用友好的 GEM-SOMA 或研究默认的 FlowHMR+WiLoR）恢复 3D 动作，再经无头 Blender Coupled IK 重定向到 glTF 2.0 游戏角色并做 Motion Quality Gate 校验；另提供 Mixamo/光学动捕 FBX 重定向路径，与 AI 视频路径共享 rig_profile.json 与导出契约。编排上支持 ComfyUI Custom Nodes 端到端与独立 CLI 两种模式，可在 Colab T4/L4 上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 虚拟演员 Jet 规范化生成视频，消除遮挡、相机漂移与道具形变
- 双模式编排：ComfyUI 端到端 Custom Nodes 或独立模块化 CLI
- 可插拔 3D HMR 后端（GEM-SOMA / FlowHMR+WiLoR），--plugin 可扩展
- Mixamo/光学动捕 FBX 重定向含武器锁定与质量门校验

## 适用场景

- 为游戏角色制作签名技能的 3D 动作动画
- 无动捕设备条件下自制游戏动效素材
- 用 Mixamo FBX 补充基础移动动作并统一重定向到自有角色

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3:  AI Mocap Pipeline: From Generative Video to Game-Ready 3D Motion
> L21: Stop buying canned animation packs or renting studios: direct **Jet** using **your own** choice of AI video model (
> L116:  - **Mode A — Full ComfyUI E2E Pipeline (Steps 2–7)**: `git clone` this repo directly into `ComfyUI/custom_nodes/B

## 星数曲线

```mermaid
xychart-beta
    title "aigengame/BYOMocap 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 7 --> 23
    line [8, 10, 12, 16, 19, 21, 22]
```

2026-12-10 8 → 2026-12-26 22（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0092a4e43f70` · [字段定义](../../DATASET.md)*
