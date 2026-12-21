# helixnow/deep-student

⭐ 516 · TypeScript · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/helixnow/deep-student) · [官网](https://www.deepstudent.cn) · 组织维护 · 中文 README

**本地优先的 AI 学习工作台：学习 agent 驱动 13 个学习应用**

面向学习者的桌面/移动工作台，用自主 agent 统一文档阅读、笔记、思维导图、题库、抽认卡、作文批改与翻译等 13 个原生应用，输出直接写入目标应用。关键机制包括目标模式多步执行与并行子 agent、Ask/Plan/Craft 分级审批与 diff 回滚、答案回溯到 PDF 页码/时间戳的引用、FSRS-6 间隔复习，以及 SQLite+LanceDB 本地存储与 WebDAV/S3 加密同步。默认本地存储无需账号，AGPL-3.0-or-later 许可。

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

- 13 个原生学习应用由 agent 直接写入（笔记/思维导图/题库/抽认卡等）
- 分级审批与 diff 审查、一键撤销的可逆编辑机制
- FSRS-6 调度与 .apkg 双向导入、AnkiConnect 同步
- 本地存储（SQLite/LanceDB）+ QR 配对加密云同步

## 适用场景

- 把 PDF/讲义/课程视频导入一个工作台完成阅读与提问
- 用间隔复习队列准备考试（含错题本与薄弱知识点）
- 拍照导入题目并让 AI 多模态批改手写作答
- 按雅思等评分细则批改作文并追踪薄弱点

## 场景标签

`知识库管理` `RAG` `多模态` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L9: An open-source, local-first AI learning workbench.
> L10: Integrates 13 native study apps operated directly by an autonomous study agent.
> L36: Conventional AI study workflows split context across browser chat tabs, PDF readers, lecture players, note editors,

## 星数曲线

```mermaid
xychart-beta
    title "helixnow/deep-student 星数(近 25 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 307 --> 535
    line [326, 328, 329, 340, 399, 451, 460, 466, 474, 481, 488, 486, 489, 493, 496, 498, 497, 500, 502, 508, 511, 512, 513, 516, 516]
```

2026-11-22 326 → 2026-12-21 516（+190）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `50386c55e109` · [字段定义](../../DATASET.md)*
