# xm2284/FinalExamHelper

⭐ 12 · TypeScript · MIT · 推送 2026-10-05 · [GitHub](https://github.com/xm2284/FinalExamHelper) · 个人维护 · 中文 README

**给大学生用 AI 从课程资料生成题库并刷题复盘**

本地优先的单用户学习系统，流程覆盖导入资料、解析/生成题目、人工审核、刷题、错题复盘与学习分析。支持导入 TXT/Markdown/DOCX/CSV/JSON/文字版 PDF 自动解析题目；通过 OpenAI-compatible Chat Completions 接口生成复习题、对主观题评分与流式讲解，未配置 AI 时客观题判分不受影响。所有生成内容先进审核区。技术栈为 React 19 + FastAPI + SQLite，API Key 仅存本机数据库，定位为本地单用户，不含注册登录与 OCR。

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

- 从课程资料自动解析题目，或经 OpenAI-compatible API 由 AI 生成复习题
- 客观题即时判分，主观题 AI 评分，AI 不可用时进入待自评状态
- 学习分析：七天作答趋势、课程正确率、题型表现、知识点掌握度
- 所有解析与生成结果先经人工审核区再发布

## 适用场景

- 把课件、笔记、旧试卷导入成可练习的题库
- 期末按顺序/乱序/错题/收藏模式刷题并复盘
- 查看知识点薄弱项与作答趋势做针对性复习

## 场景标签

 · 领域:教育/学习工具

## 证据(README 行号)

> L12: 一个本地优先的单用户学习系统，把"整理资料 → 生成题目 → 人工审核 → 刷题 → 错题复盘 → 学习分析"连接成完整闭环。
> L14: 系统支持解析已有试题，也可以通过 OpenAI-compatible API 根据课程资料生成题目。所有生成内容都会先进入审核区，不会未经确认直接发布。
> L109: |AI 集成|OpenAI-compatible Chat Completions（异步流式）|

## 星数曲线

```mermaid
xychart-beta
    title "xm2284/FinalExamHelper 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 12]
```

2026-12-14 11 → 2026-12-23 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `0dbe9aa634cc` · [字段定义](../../DATASET.md)*
