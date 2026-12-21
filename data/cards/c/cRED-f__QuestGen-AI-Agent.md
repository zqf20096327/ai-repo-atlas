# cRED-f/QuestGen-AI-Agent

⭐ 23 · Python · MIT · 推送 2026-10-29 · [GitHub](https://github.com/cRED-f/QuestGen-AI-Agent) · 个人维护

**面向教授的课程材料问答与 AI 出题工作区**

面向教授的出题工作台，将课程材料问答、学术研究、题目草拟、人工审核与可打印试卷生成整合在一个对话界面中。提供 Chat/Agent/Exam 三种模式：Agent 模式通过计划审批后生成题目草稿，Exam 模式支持直接生成或导入草稿并导出学生版/教师版 PDF/DOCX。关键机制包括 SQLite FTS5 课程内检索、引用页码来源、分批生成与人工审批门控；Agent 模式依赖支持流式工具调用的模型，幻灯片视觉分析需 LibreOffice。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Chat/Agent/Exam 三种工作流，草稿到试卷的交接保留已选题目
- 人工审批门控：AI 生成的题目在审核前保持草稿状态，改动需重新审批
- 课程内检索（SQLite FTS5、可选 Ollama embeddings）与页码/幻灯片引用
- 导出学生版（省略解答）与教师版（含答案与解析）PDF/DOCX

## 适用场景

- 基于上传的课程材料生成测验与试卷草稿并逐题修订
- 与课程资料对话并获取带引用的回答
- 生成学生版与教师版两套试卷导出

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L4:  An AI-powered, course-grounded assessment workspace for professors.
> L13: - **Agent Mode** — Discuss assessment goals, research course or web sources when needed, approve a proposed plan, t
> L20: **Human approval is required.** AI-generated questions remain drafts until reviewed. Changes to an approved plan or

## 星数曲线

```mermaid
xychart-beta
    title "cRED-f/QuestGen-AI-Agent 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-22 23 → 2026-12-21 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `869b2da86c2f` · [字段定义](../../DATASET.md)*
