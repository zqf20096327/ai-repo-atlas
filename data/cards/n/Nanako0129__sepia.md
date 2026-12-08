# Nanako0129/sepia

⭐ 4,045 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Nanako0129/sepia) · 个人维护 · 中文 README

**给 Agent 加载的去 AI 味写作技能包，修复叙事架构与文体规则**

以标准 SKILL.md 形式分发的写作技能，任何兼容 Agent Skills 标准的 agent 均可加载，并提供 Skills CLI 一键安装与 Claude Code、Codex、Grok Build、Antigravity、QwenPaw 的原生插件包。核心机制是基于 StoryScope 研究的三段修订协议：先修叙事架构，再修语篇节奏，最后处理表层风格；虚构写作走叙事修复，发布说明、PR 回复、复盘、工单、技术文章各配对应文体规则。支持 write/review/refactor/recreate 四种操作与可选声音技能叠加，中文风格校准有独立证据层。不支持单独安装包装器，需装完整插件包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于叙事结构特征研究的三段式写作/修订协议（架构→语篇→表层）
- write/review/refactor/recreate 四种操作与各平台原生入口命令
- 可叠加的声音/人设技能接口，含 Hemingway 与台湾长篇报道等内置档案
- 中文风格校准基于 HC3 语料与台湾新闻语料等多层证据

## 适用场景

- 让 agent 生成的虚构小说去掉可检测的 AI 叙事特征
- 撰写符合发布说明、PR 回复、复盘等场合规范的专业文档
- 为写作者建立可复用的人设档案并校验其结构

## 场景标签

`AI 写作` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: > De-AI writing at the layer that actually gives AI away. Fiction gets its narrative architecture repaired before an
> L9: A portable Agent Skill: any agent that speaks the standard can load it, and the Skills CLI, which supports 77+ agent

## 星数曲线

```mermaid
xychart-beta
    title "Nanako0129/sepia 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3655 --> 4080
    line [3690, 3767, 3787, 3798, 3807, 3816, 3821, 3840, 3865, 3889, 3901, 3912, 3916, 3929, 3940, 3957, 3960, 3968, 3974, 3986, 3995, 4006, 4016, 4031, 4037, 4045, 4045]
```

2026-11-08 3,690 → 2026-12-08 4,045（+355）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `e44fbb5c79ae` · [字段定义](../../DATASET.md)*
