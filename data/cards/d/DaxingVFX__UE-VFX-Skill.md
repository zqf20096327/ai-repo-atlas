# DaxingVFX/UE-VFX-Skill

⭐ 53 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/DaxingVFX/UE-VFX-Skill) · 组织维护 · 中文 README

**面向 UE5 Niagara 的 Claude Code/Codex 特效制作技能包**

提供四个可装入 agent 技能目录的 SKILL.md 技能包：Unreal VFX（拆解参考视频并制作/检查 Niagara 特效）、Handoff（从设计稿规划空间与节奏）、Guiyue Free（归玥免费版母材质参数索引）、ArtSkill（美术设计评审，现已下架）。安装方式为下载安装包或源码包，解压后放入 $HOME/.agents/skills/ 目录。使用时需备份 UE 工程并确认可修改资产范围；团队在 UE 5.9.0 上做过兼容性验收，要求使用前核对编辑器工具与参数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个独立可装的 SKILL.md 技能：Unreal VFX/Handoff/Guiyue Free/ArtSkill
- 从参考视频拆解节奏与运动、从设计稿规划特效形态与出场消散
- 归玥免费版 v5.7.2 母材质的开关、参数与动态通道索引（不含材质资产）
- 工程检查与自动化评审脚本，评分脚本仅对输入分数加权

## 适用场景

- 照参考视频复刻一段游戏特效并在 UE 工程中落地
- 把原画/分镜拆成 Niagara 的空间层次与运动节奏
- 查询归玥免费版母材质可用参数以调整特效
- 对已完成的特效工程做改动检查与成片复查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: 一套面向 Unreal Engine Niagara 的 AI 辅助特效制作工具。可以从参考视频拆解节奏和运动，也可以从一张设计稿规划特效的形态、材质、出场和消散，再回到工程里制作与复查。
> L99: 首次使用请下载上表中需要的安装包，解压后把含有 `SKILL.md` 的同名目录放进 `$HOME/.agents/skills/`，然后新建对话。目前可下载的三个 Skill 均可单独安装。同一 Skill 的不同版本请选择其中
> L119: |Unreal VFX|`$unreal-vfx`|拆解参考视频，制作 Niagara 特效，编排镜头并检查工程改动与成片|

## 星数曲线

```mermaid
xychart-beta
    title "DaxingVFX/UE-VFX-Skill 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 13 --> 56
    line [16, 23, 53]
```

2026-12-16 16 → 2026-12-18 53（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `333022e2a1cd` · [字段定义](../../DATASET.md)*
