# DaxingVFX/UE-VFX-Skill

⭐ 71 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/DaxingVFX/UE-VFX-Skill) · 组织维护 · 中文 README

**面向技术美术的 UE5 Niagara 特效 AI 辅助制作技能包**

为 Claude Code 与 Codex 提供的 Unreal Engine Niagara 特效技能集，含 4 个可单独安装的 Skill：拆解参考视频制作 Niagara 特效、从设计稿规划特效动作与节奏、查询归玥免费版母材质参数、特效美术评审（ArtSkill 暂时下架）。通过把含 SKILL.md 的目录放入 $HOME/.agents/skills/ 安装。团队在 UE 5.9.0 上完成过一次制作与成片验收，提醒使用前核对编辑器工具与参数。原创代码与文档按 MIT 许可，不含第三方材质资产与课程内容。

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

- Unreal VFX：拆解参考视频、制作 Niagara 特效并检查工程改动
- Handoff：把原画与分镜拆成空间层次、运动节奏和材质变化
- Guiyue Free：查询归玥免费版 v5.7.2 母材质的开关与参数
- 提供安装包 SHA-256 校验清单与变更记录

## 适用场景

- 从参考视频复刻游戏特效并编排镜头
- 把设计稿转化为 Niagara 动态特效方案
- 在 Claude Code 中检查 UE 工程改动与成片质量

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: 一套面向 Unreal Engine Niagara 的 AI 辅助特效制作工具。可以从参考视频拆解节奏和运动，也可以从一张设计稿规划特效的形态、材质、出场和消散，再回到工程里制作与复查。
> L99: 首次使用请下载上表中需要的安装包，解压后把含有 `SKILL.md` 的同名目录放进 `$HOME/.agents/skills/`，然后新建对话。目前可下载的三个 Skill 均可单独安装。同一 Skill 的不同版本请选择其中
> L117: |项目|调用名|用途|

## 星数曲线

```mermaid
xychart-beta
    title "DaxingVFX/UE-VFX-Skill 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 11 --> 76
    line [16, 23, 53, 60, 63, 68, 71]
```

2026-12-16 16 → 2026-12-23 71（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d0f3d3049a3f` · [字段定义](../../DATASET.md)*
