# gygy-open/question-bank

⭐ 102 · Python · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/gygy-open/question-bank) · [官网](https://gygy-open.github.io/question-bank/) · 组织维护 · 中文 README

**面向教师与教研团队的 AI 题库与组稿系统**

QuestionBank 是覆盖题库建设全流程的系统：AI 智能导入（Word/Markdown/图片/.zip，抽取后经审核入库）、多学科题库管理（母子题、知识点/标签、LaTeX 富文本）、树形知识点向量化入库并以 RAG 自动匹配、审核工作流（草稿→待审→发布→归档）、组稿工作台导出 Word/LaTeX，以及可预览改动的人工确认式 AI 助手。桌面版内置后端、前端与 SQLite，免装数据库；多人协作走 Docker Compose（MySQL + ChromaDB）。AGPL-3.0-or-later 协议，网络服务需公开修改代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 智能导入 Word/Markdown/图片，三步流程（上传→审核→入库）
- 知识点树形体系向量化入库，支持 RAG 自动匹配
- AI 助手对稿件改动先预览、由用户应用或放弃
- 桌面版内置后端与 SQLite，双击安装无需数据库或 Docker

## 适用场景

- 把现有 Word 试卷批量导入并结构化入库
- 按学科知识点组卷并导出 Word/LaTeX 稿件
- 教研团队按学科角色分工审核发布试题
- 局域网内多人共享同一题库

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: # QuestionBank —— AI 原生的题库与组稿系统
> L15: |智能导入|Word / Markdown / 图片，以及带本地图片的 .zip 或整个文件夹；AI 智能抽取或标签精准解析，三步流程（上传 → 审核 → 入库）。详见 智能导入|
> L18: |知识点体系|按学科组织的树形知识点，向量化入库，支持 RAG 自动匹配|

## 星数曲线

```mermaid
xychart-beta
    title "gygy-open/question-bank 星数(近 10 点)"
    x-axis ["2026-11-11", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-29", "2026-12-07", "2026-12-10"]
    y-axis "stars" 93 --> 103
    line [94, 95, 96, 95, 96, 97, 98, 100, 101, 102]
```

2026-11-11 94 → 2026-12-10 102（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `7df449f4b9ae` · [字段定义](../../DATASET.md)*
