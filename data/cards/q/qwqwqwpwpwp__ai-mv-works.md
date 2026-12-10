# qwqwqwpwpwp/ai-mv-works

⭐ 3 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/qwqwqwpwpwp/ai-mv-works) · 个人维护 · 中文 README

**AI 生成静帧合成二次元 MV 的作品集与工作流**

该仓库收录以 AI 生成静帧逐帧合成动画 MV 的成果与配套资产：works/ 目录按作品组织画集（封面、按幕分组的静帧），skills/ 提供一个可在 Claude Code 中执行的 still-frame-mv 技能，用中文写明完整工作流步骤，templates/ 提供新作品起始模板（AGENTS.md、角色设定、分镜清单）。流程为歌曲分析→故事与角色设定→shots.py 统一管理镜头→WebGL 运镜合成，不使用 img2video；另提供 codex-image、contact-sheet、title-card、flash-scan 等独立工具仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- works/ 内每部作品配有画集（封面、分幕静帧、封面候选）
- still-frame-mv 技能把整个 MV 制作流程写成 AI 可执行的中文步骤
- templates/ 提供 AGENTS.md、角色设定与分镜清单起始模板
- 以静帧×运镜×WebGL 合成，不使用 img2video

## 适用场景

- 为歌曲制作 AI 生成的动画 MV
- 复用该工作流与模板开始新的 MV 作品
- 参考成品的画集与分镜组织方式

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5:  Stills × camera moves × WebGL — anime music videos composited frame by frame from AI-generated stills, plus the reu
> L17: |`skills/`|A Claude Code skill, `still-frame-mv`: the whole workflow written as steps an AI can follow (in Chinese)

## 星数曲线

```mermaid
xychart-beta
    title "qwqwqwpwpwp/ai-mv-works 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `2deea91851c1` · [字段定义](../../DATASET.md)*
