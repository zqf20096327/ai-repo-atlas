# xjlx00/ai-sprite-pipeline

⭐ 3 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/xjlx00/ai-sprite-pipeline) · 个人维护 · 中文 README

**独立游戏开发者用 AI 批量制作 2D 角色帧动画的流程工具包**

从独立游戏《下一只极品》制作中提炼的可复用流程：三视图拆分、Meowa 生成、本地 ComfyUI BiRefNet-HR 抠图、AI 精修问题帧、人工挑帧、导出精灵图集接入 Godot 4。包含本地网页版帧图工具（Python 服务）、Meowa 生成规范文档与辅助脚本、可在 Codex 与 Claude Code 中使用的 8 个修帧/抠图技能目录。帧图工具仅监听本机 127.0.0.1，Meowa 付费接口调用仅限其脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六步流程覆盖从三视图到导出精灵图集接入 Godot 4
- 8 个 AI 技能：去染绿、补出画布帧、去特效、批量后处理、BiRefNet-HR 抠图等
- 本地帧图工具支持智能抽帧、事件标记、版本管理与批量调整
- 技能目录同时兼容 Codex 与 Claude Code

## 适用场景

- 批量制作 2D 游戏角色的待命/攻击/受击等帧动画
- 把 AI 生成的带背景动画抠成透明素材并修掉问题帧
- 在帧图工具里人工挑帧、标事件并导出精灵图集

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: > **English:** A workflow and toolkit for mass-producing 2D game character frame animations with AI: a local frame-r
> L5: 用 AI 批量做 2D 游戏角色帧动画的一套流程和工具：**帧图工具**（本地网页，挑帧、调时长、标关键帧、确认）＋ **Meowa 生成规范**（参数、画布、提示词的做法和理由）＋ **AI 技能**（去染绿、补画布外帧、去特效、
> L94: ## 在 Codex 和 Claude Code 里使用技能

## 星数曲线

```mermaid
xychart-beta
    title "xjlx00/ai-sprite-pipeline 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `74a4fcd66978` · [字段定义](../../DATASET.md)*
