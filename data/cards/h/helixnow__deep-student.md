# helixnow/deep-student

⭐ 489 · TypeScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/helixnow/deep-student) · [官网](https://www.deepstudent.cn) · 组织维护 · 中文 README

**面向学习者的本地优先 AI 学习工作台：12 个学习应用由自主 agent 直接操作**

基于 Electron 的桌面/移动学习工作台，将聊天、笔记、思维导图、题库、闪卡、翻译、作文批改等 12 个应用统一在一个本地优先工作区，由自主学习 agent 直接读写各应用内容。核心机制包括：风险分级审批与逐轮 diff/一键撤销的可逆编辑、保留到 PDF 页码/媒体时间戳的端到端来源回链、FSRS-6 间隔重复调度、SQLite/LanceDB 本地存储（无需账号）、WebDAV/S3 加密同步。AGPL-3.0-or-later 许可，支持 15 个预设模型供应商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个原生学习应用由自主学习 agent 直接操作，输出写入目标应用
- 答案、笔记、闪卡保留可点击引用，跳回 PDF 页码/思维导图节点/媒体时间戳
- FSRS-6 调度与 .apkg 双向导入导出及 AnkiConnect 同步，无需安装外部 Anki
- 15 个预设模型供应商，支持 keyless 本地 Ollama 与多模型并排对比

## 适用场景

- 导入讲义或历年真题，按考试日期生成每日优先复习队列
- 用 AI Paper Guide 深读长论文并导出带标注的 PDF
- 本地录课或 B 站课程转写，做时间戳锚定的问答与章节讲义

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L9: An open-source, local-first AI learning workbench.
> L10: Integrates 12 native study apps operated directly by an autonomous study agent.
> L36: Conventional AI study workflows split context across browser chat tabs, PDF readers, lecture players, note editors,

## 星数曲线

```mermaid
xychart-beta
    title "helixnow/deep-student 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 272 --> 508
    line [291, 308, 310, 312, 315, 318, 319, 320, 321, 324, 326, 328, 329, 340, 399, 451, 460, 466, 474, 481, 488, 486, 489, 489]
```

2026-11-07 291 → 2026-12-07 489（+198）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2b1b2ef75358` · [字段定义](../../DATASET.md)*
