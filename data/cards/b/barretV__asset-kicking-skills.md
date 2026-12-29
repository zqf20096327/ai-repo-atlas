# barretV/asset-kicking-skills

⭐ 13 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/barretV/asset-kicking-skills) · 个人维护

**为编码 agent 提供本地游戏资产生成的技能集**

一套安装在编码 agent（Claude Code、Codex、Cursor 等）上的技能包，用于在本地 GPU 上生成游戏资产：绘画式 2D 插画与概念图、真实像素画、概念图转 3D 建模、SkinTokens 自动绑骨与 Blender 动画、程序化与 AI 音效。核心机制是 forge loop：生成候选并由 agent 按分数门槛评级迭代，另提供零安装仪表盘监控。按 GPU 显存分档（6/8/12/24 GB 与 CPU-only），默认模型均允许商用，模型权重不随仓库存储、由用户批准后下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- forge loop 生成-评级-修正循环，按分数门槛迭代至达标
- 像素画基于 8×8 真实网格与 LoRA，支持 Aseprite 逐格编辑与精灵图导出
- TRELLIS.2 + Hi3D 概念转 3D、SkinTokens 自动绑骨、Blender 动画验证
- 双音效引擎：无 GPU 程序化合成 + Stable Audio 3 Small-SFX AI 音效

## 适用场景

- 为在研游戏生成概念图、UI 套件与物品图标
- 批量产出风格统一的像素精灵与动画
- 把 2D 概念图转成绑骨可动的游戏 3D 模型
- 生成并后期处理游戏音效

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3:  Local AI game art, 3D models, animation and sound effects, on the GPU you already have.
> L12: Claude Code, Codex, Cursor or any agent that can run commands will check your hardware, show you every file it want
> L18: Not just pixel art: full painted illustration. Characters, creatures, props, key art, card art, portraits, items. T

## 星数曲线

```mermaid
xychart-beta
    title "barretV/asset-kicking-skills 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-24", "2026-12-29"]
    y-axis "stars" 2 --> 14
    line [3, 4, 5, 6, 8, 9, 10, 11, 12, 13, 13]
```

2026-11-30 3 → 2026-12-29 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3f5339d778fe` · [字段定义](../../DATASET.md)*
