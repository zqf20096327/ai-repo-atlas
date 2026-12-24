# aigengame/BYOMocap

⭐ 19 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/aigengame/BYOMocap) · [官网](https://aigengame.xyz/byomocap/) · 组织维护 · 中文 README

**游戏开发者用 AI 视频生成免服装动作捕捉，导出游戏可用 3D 动画**

一条从生成式视频到游戏就绪 3D 动作的处理流水线：用内建虚拟演员 Jet 生成关键帧锚定的慢动作视频，经 SPAN 超分、FlowHMR 人体恢复、WiLoR-mini 手部恢复与融合，再由 headless Blender 的 Coupled IK 重定向到目标角色并导出 glTF 2.0。提供 ComfyUI 自定义节点端到端与独立 CLI 两种运行模式，另含 Mixamo/光学动捕 FBX 的通用重定向脚本，双来源共享同一 RigProfile 与导出契约。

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

- ComfyUI Custom Nodes 与 Standalone Modular CLI 双模式编排
- Jet 虚拟演员规范：35° 固定机位网格、关节色带、刚性道具抑制视频变形
- 双来源动作闭环：AI 视频定制技能 + Mixamo/光学动捕 FBX 基础位移
- 武器锁定、脚底贴地、循环无缝保留与 Gate-4 自动 QA

## 适用场景

- 为游戏角色生成定制武打/特技动画而无需动捕棚
- 把 Mixamo 或商业光学动捕 FBX 批量重定向到自有角色骨架
- 在 Colab T4/L4 上以 notebook 方式跑通视频到动作全流程

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L19: Stop buying canned animation packs or renting studios: direct **Jet** using **your own** choice of AI video model (
> L110:  - **Mode A — Full ComfyUI E2E Pipeline (Steps 2–7)**: `git clone` this repo directly into `ComfyUI/custom_nodes/B
> L112: - **Default 3D Body Recovery (`flowhmr_base` + `--static_camera`)**: Preserves explosive martial poses (airborne t

## 星数曲线

```mermaid
xychart-beta
    title "aigengame/BYOMocap 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7 --> 20
    line [8, 10, 12, 16, 19, 19]
```

2026-12-10 8 → 2026-12-24 19（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `0cc781805aaf` · [字段定义](../../DATASET.md)*
