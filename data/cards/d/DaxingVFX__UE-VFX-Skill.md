# DaxingVFX/UE-VFX-Skill

⭐ 53 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/DaxingVFX/UE-VFX-Skill) · 组织维护 · 中文 README

**面向 UE5 Niagara 特效制作的 Claude Code/Codex 技能包**

为 Claude Code 与 Codex 提供的一组 Niagara 特效制作技能包，包含四个 Skill：拆解参考视频并制作/检查 Niagara 特效、从设计稿规划特效动作、归玥免费版母材质参数索引、特效美术设计与评审（暂下架）。安装方式为下载安装包后把含 SKILL.md 的目录放入 $HOME/.agents/skills/。团队在 UE 5.9.0 上完成过一次制作验收，README 要求使用前核对当前编辑器可用工具与参数，并提示先备份 UE 工程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个可单独安装的 Skill，覆盖视频复刻、设计稿规划、参数索引与美术评审
- 安装方式为将含 SKILL.md 的目录放入 $HOME/.agents/skills/
- 提供安装包与源码包下载及 SHA-256 校验清单
- UE 5.9.0 上完成过一次 Niagara 制作、Sequencer 编排与成片验收

## 适用场景

- 用 AI 从参考视频拆解节奏并复刻 Niagara 特效
- 把原画与分镜拆解为空间层次和运动节奏规划
- 查询归玥免费版母材质的开关与参数
- 对特效成片做配色、形态与节奏的返修评审

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L97: 首次使用请下载上表中需要的安装包，解压后把含有 `SKILL.md` 的同名目录放进 `$HOME/.agents/skills/`，然后新建对话。目前可下载的三个 Skill 均可单独安装。同一 Skill 的不同版本请选择其中
> L115: |项目|调用名|用途|
> L117: |Unreal VFX|`$unreal-vfx`|拆解参考视频，制作 Niagara 特效，编排镜头并检查工程改动与成片|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `fb4217f21a37` · [字段定义](../../DATASET.md)*
