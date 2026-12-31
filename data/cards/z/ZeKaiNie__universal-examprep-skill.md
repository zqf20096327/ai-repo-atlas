# ZeKaiNie/universal-examprep-skill

⭐ 738 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ZeKaiNie/universal-examprep-skill) · [官网](https://zekainie.github.io/universal-examprep-skill/) · 个人维护 · 中文 README

**面向学生的备考教练技能：从讲义逐题教学并防幻觉**

以 Agent Skill 形式安装在 Claude Code、Codex、Cursor 等编码代理上运行的备考教练：学生放入讲义、作业与答案、往年试卷和公式表后，它按题目逐条教学，每题从引用的公式表条目出发推导，生成单条件变形题并以评分标准逐步批改学生作答。每条事实附 `file p.N` 出处，AI 补充内容用 🟡 标记。跨会话用 📍 行记录进度，纯 Python 标准库离线运行，无 API key，14 个文件约 160 KB，另提供两个版本（Flash/full）。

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

- 逐题教学：每个知识点在首次用到的题目中讲解一次，重复题目只解一次
- 每条事实附页码引用，AI 添加内容与无出处答案分别以 🟡/⚠️ 标记
- 从公式表/讲义定义出发推导，并以单条件变形题与真实作业题测验
- 无 API key、离线运行（Python 标准库），支持 small/large 模型档位

## 适用场景

- 期末复习时按课程自己的题目逐题刷题并追踪错题
- 考前突击：让教练安排每日复习计划并生成小抄
- 二语考试场景下把题目关键短语映射为可写的考试用语

## 场景标签

 · 领域:教育/AI 辅导

## 证据(README 行号)

> L5: An open-source tutoring skill for Claude Code, Codex, Cursor, Windsurf, Antigravity and Gemini CLI. Give it your sli
> L35: |**Every fact cited**|`file p.N` on each fact, 🟡 for what the AI added, ⚠️ for any answer your materials do not con
> L95: - **Small and safe.** The installed skill is 14 files, about 160 KB. It runs offline with the Python standard libra

## 星数曲线

```mermaid
xychart-beta
    title "ZeKaiNie/universal-examprep-skill 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 373 --> 771
    line [406, 525, 540, 556, 559, 562, 568, 574, 589, 594, 595, 603, 607, 610, 632, 677, 688, 693, 698, 706, 711, 716, 721, 723, 726, 738]
```

2026-12-01 406 → 2026-12-31 738（+332）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `df8ce23bbc55` · [字段定义](../../DATASET.md)*
