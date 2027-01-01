# aigengame/BYOMocap

⭐ 37 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/aigengame/BYOMocap) · [官网](https://aigengame.xyz/byomocap/) · 组织维护 · 中文 README

**游戏开发者的本地 AI 视频转 3D 动作捕捉管线**

从生成视频到游戏可用 3D 动作的端到端管线：用虚拟动捕演员 Jet 生成关键帧锚定的慢动作视频（MiniMax-H3/tela、Wan 等），经 SPAN 超分后由可插拔 3D HMR 后端（GEM-SOMA 或 FlowHMR+WiLoR）提取动作，再经 Two-Bone IK / Foot IK / Weapon IK 重定向为 glTF 2.0 动画；另支持 Mixamo/Optical FBX 源。提供 ComfyUI 节点图与声明式 CLI 双模式，MIT 许可，Python 3.10–3.12，README 附 8 GB RTX 4060 实测数据与 docs/CLI_PIPELINE.md 说明文档。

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

- 三种视频生成模式：单帧 I2V、三关键帧 FLF2V 分段拼接、真人视频 Ref2VA 迁移
- 可插拔后端：tela/ComfyUI 视频引擎，GEM-SOMA（商业友好）或 FlowHMR+WiLoR（研究默认）
- 双动作源统一管线：AI 视频 + Mixamo/Optical FBX 重定向，含 Motion Quality Gate 校验
- README 附 8 GB RTX 4060 Laptop 分阶段实测时长与峰值 VRAM 数据

## 适用场景

- 没有动捕服装和棚拍条件时为游戏角色生成自定义动作动画
- 把真人参考视频的动作迁移到自有游戏角色的 glTF 2.0 骨架
- 在 8 GB 消费级 GPU 或 Colab 上本地完成动作捕捉管线
- 为标准移动与常规动作用 Mixamo FBX 批量重定向到统一角色骨架

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3:  Open-Source AI Mocap Pipeline: From Generative Video to Game-Ready 3D Motion — Runs End-to-End on 8 GB Consumer GPU
> L35: - **Tier 1 · Dual-Mode Orchestration**: Run **Mode A (ComfyUI visual node graph)** or **Mode B (declarative modular
> L83: - **Source A — AI Video via `Jet` (Signature Custom Skills)**: Because **Jet** and keyframe-anchored `0.5×` slow-mo

## 星数曲线

```mermaid
xychart-beta
    title "aigengame/BYOMocap 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6 --> 39
    line [8, 10, 12, 16, 19, 21, 22, 24, 26, 35, 37, 37]
```

2026-12-10 8 → 2027-01-01 37（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `de198ff51ee4` · [字段定义](../../DATASET.md)*
