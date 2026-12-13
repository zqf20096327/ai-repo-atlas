# lixiaoxiao9888-create/manju-laoli-skill

⭐ 3,815 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/lixiaoxiao9888-create/manju-laoli-skill) · 个人维护 · 中文 README

**给 AI 助手用的 AIGC 短剧/漫剧全流程创作规则库**

以 OpenClaw Skill 形式提供的 Agent 技能包：1 个总控（short-drama-director）加 10 个子技能，覆盖立项锁、剧本、资产锁定、分镜、七段式投喂提示词与 C1~C41 机检质检共 53 份规则库。用户回答 5 个前置问题，锁系统、子技能路由与机检由总控内部完成；本包不持有图片，交付提示词与《素材接线单》，图由用户在即梦/Seedance 等平台自行生成。部署为 11 个目录同级安装，附 validate_prompt.py 与 gate_check.py 检查脚本。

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

- 1 总控 + 10 子技能四层纵深架构，53 份规则库
- 五道前置锁 + I 画风锁：未指定必须停下询问
- 七段式结构化投喂提示词 + 素材接线单 + 机检 C1~C41
- 通用/玄幻仙侠/真人写实三大打戏分镜引擎

## 适用场景

- 用 AI 助手从一句话需求生成可直接投喂视频模型的短剧提示词
- AI 短剧/广告片制作中锁定角色与场景的跨镜一致性
- 武打/动作场面的分镜设计与预演
- 成片前的连续性质检与投喂闸门检查

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L28: 一套**给 AI 助手执行的 AIGC 全流程创作规则库**（OpenClaw Skill / Agent 技能包）。不是一份长提示词，而是一套**可路由、可挂载、可机检**的导演系统：**1 个总控**（`short-drama
> L187: **An industrial, full-pipeline creation skill package for AIGC audiovisual works — from one-line brief to feed-rea

## 星数曲线

```mermaid
xychart-beta
    title "lixiaoxiao9888-create/manju-laoli-skill 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 3177 --> 3873
    line [3235, 3328, 3368, 3399, 3502, 3551, 3606, 3635, 3654, 3674, 3703, 3767, 3793, 3815]
```

2026-11-27 3,235 → 2026-12-13 3,815（+580）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `26528c824670` · [字段定义](../../DATASET.md)*
