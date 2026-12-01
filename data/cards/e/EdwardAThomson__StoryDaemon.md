# EdwardAThomson/StoryDaemon

⭐ 44 · Python · 推送 2026-11-29 · [GitHub](https://github.com/EdwardAThomson/StoryDaemon) · 个人维护

**面向创作者的自治 agent 长篇小说生成系统**

Python 编写的长篇小说生成系统，通过 story tick 循环逐场景推进：多阶段规划器基于向量索引和角色/地点花名册形成战术计划，写手按严格 POV 写出场景，随后经连续性检查、张力评分、实体状态裁决、事实抽取与大纲摘要更新等 15 个步骤处理。不预写大纲，叙事结构通过迭代演化；支持检查点快照、项目续写，并可将手稿导出为 Markdown/HTML/EPUB/PDF。默认后端为 Codex CLI，也可配置 API 或其他 CLI 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- story tick 循环逐场景生成，Python 负责剧情位置、LLM 负责实现方式
- 演化记忆系统：角色、地点、开放伏笔、目标层级、世界观规则随写作更新
- 张力评分（0-10）与弧线目标的有限修正机制
- 死亡/消失/毁坏等实体状态需引用场景证据并通过单条裁决才被记录

## 适用场景

- 让 agent 自动规划并写出长篇小说草稿
- 给定了类型/前提/世界观后让故事结构自然涌现
- 从 JSON 世界文件导入设定作为故事背景
- 需要检查点、续写与多格式手稿导出的长篇写作流程

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: StoryDaemon is a Python-based system that generates long-form fiction through an autonomous agent that plans, writes
> L17: - 🤖 **Agentic Architecture** - LLM-driven agent makes autonomous decisions using structured tools
> L78: StoryDaemon uses a **story tick loop** where each tick produces one scene. The layering principle: **Python owns wh

## 星数曲线

```mermaid
xychart-beta
    title "EdwardAThomson/StoryDaemon 星数(近 4 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-11-10", "2026-12-01"]
    y-axis "stars" 40 --> 45
    line [41, 43, 44, 44]
```

2026-10-29 41 → 2026-12-01 44（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `e64d765b5ba3` · [字段定义](../../DATASET.md)*
