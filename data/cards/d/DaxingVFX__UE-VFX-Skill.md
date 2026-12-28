# DaxingVFX/UE-VFX-Skill

⭐ 82 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/DaxingVFX/UE-VFX-Skill) · 组织维护 · 中文 README

**给特效师的 UE5 Niagara AI 技能包：视频复刻与设计稿转特效**

面向 Unreal Engine Niagara 的 AI 辅助特效制作工具集，以 Claude Code 与 Codex 可加载的 Skill 形式分发。含四个 Skill：拆解参考视频并制作 Niagara 特效与编排镜头（Unreal VFX）、把设计稿拆成空间层次与运动节奏（Handoff）、查询归玥免费版母材质参数（Guiyue Free）、美术设计与评审（ArtSkill，暂下架）。安装方式为解压后放入 $HOME/.agents/skills/ 目录。预览版峰值与消散需人工检查，团队在 UE 5.9 上验证过一次完整流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四个独立 Skill：视频复刻、设计稿转 Niagara、材质参数索引、美术评审
- Handoff 区分画面证据与设计推演，输出空间层次与运动节奏规划
- 提供安装包与源码包下载，附 SHA-256 校验清单
- 原创代码与文档按 MIT 许可证授权

## 适用场景

- 从参考视频拆解节奏与运动，在 UE 工程里制作 Niagara 特效
- 把原画与分镜规划成特效的形态、材质与出场消散
- 查询归玥免费版母材质的开关与参数

## 场景标签

 · 领域:游戏开发/技术美术

## 证据(README 行号)

> L5: 一套面向 Unreal Engine Niagara 的 AI 辅助特效制作工具。可以从参考视频拆解节奏和运动，也可以从一张设计稿规划特效的形态、材质、出场和消散，再回到工程里制作与复查。
> L103: 首次使用请下载上表中需要的安装包，解压后把含有 `SKILL.md` 的同名目录放进 `$HOME/.agents/skills/`，然后新建对话。目前可下载的三个 Skill 均可单独安装。同一 Skill 的不同版本请选择其
> L123: |Unreal VFX|`$unreal-vfx`|拆解参考视频，制作 Niagara 特效，编排镜头并检查工程改动与成片|

## 星数曲线

```mermaid
xychart-beta
    title "DaxingVFX/UE-VFX-Skill 星数(近 12 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 10 --> 88
    line [16, 23, 53, 60, 63, 68, 71, 72, 75, 77, 79, 82]
```

2026-12-16 16 → 2026-12-28 82（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3eca5088b764` · [字段定义](../../DATASET.md)*
