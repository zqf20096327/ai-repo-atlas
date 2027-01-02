# newdeme/monograph-writing

⭐ 10 · Python · Apache-2.0 · 推送 2026-09-22 · [GitHub](https://github.com/newdeme/monograph-writing) · 个人维护 · 中文 README

**学术长稿批次化写作 Agent Skill：跨会话续写、防编造引用**

以 Agent Skill 形式分发的学术书稿写作流程系统：由用户的 AI 助手驱动五个本地 Python 脚本，完成项目初始化、批次推进、稿件校验、数据图生成与 Word 合稿；进度账本持久化到文件以支持多会话与多人接力，引用仅限用户自备语料并逐条对源核验，图示只能来自登记数据文件。面向写长篇学术稿件（专著、教材、学位论文）的教授、研究者与研究生，无需编程知识。脚本输出与账本模板目前为中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 进度账本持久化到文件，支持跨会话与多人接力续写
- 自备证据语料边界：AI 只检索用户提供的材料并逐条核验引用
- 校验脚本覆盖编号、字数、图表号与关键数字一致性，错误归零才收批
- 五个脚本纯 Python 标准库实现，本地运行、无网络遥测

## 适用场景

- 写十几章的学术专著或教材，分批次推进不丢进度
- 学位论文写作：创新点登记、盲审匿名化与查重纪律
- 多人协作合写时通过交接文档接力同一工作流
- 从登记数据文件生成统计图并合成交付 Word 稿

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L12: > Turn "writing a 12-chapter book" into an AI-assisted, script-validated, multi-author pipeline — with a hard no-fa
> L83: The AI runs `init_project.py` to scaffold the project, then confirms word-count tiers and your evidence-corpus setu
> L120: - **Platform compatibility**: follows the Agent Skills open specification; works with any compliant AI assistant.

## 星数曲线

```mermaid
xychart-beta
    title "newdeme/monograph-writing 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `d37ce311980a` · [字段定义](../../DATASET.md)*
