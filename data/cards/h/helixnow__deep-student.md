# helixnow/deep-student

⭐ 496 · TypeScript · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/helixnow/deep-student) · [官网](https://www.deepstudent.cn) · 组织维护 · 中文 README

**面向学习者的本地优先 AI 学习工作台：13 个学习应用由自治学习代理驱动**

DeepStudent 是一个 Electron 桌面端（另有移动端与 WebUI）的本地优先学习工作台，将文档阅读、笔记、思维导图、题库、抽认卡、作文批改、翻译等 13 个原生应用统一在同一工作区，由自治学习代理直接在应用内写入结构化输出。关键机制包括：Ask/Plan/Craft 分级权限审批与按轮次 diff 撤销、基于 FSRS-6 的间隔重复调度、SQLite+LanceDB 本地存储与来源回链（PDF 页码/时间戳引用）。移动端 Android 为 WebDAV 单一同步后端；iOS 需经 Xcode 源码构建。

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

- 13 个原生学习应用由代理直接操作，输出落入目标应用
- FSRS-6 间隔重复与 .apkg 双向导入/AnkiConnect 同步，无需外部 Anki
- 15 个预设模型提供商、9 个搜索引擎、6 个 OCR 引擎可配置
- 本地 SQLite/LanceDB 存储无需账号，支持 WebDAV/S3 加密同步

## 适用场景

- 把课件 PDF、录播课、B 站课程导入同一工作区进行阅读与问答
- 整理笔记与思维导图并按考试日期安排每日复习队列
- 用 AI 批改作文并按雅思/考研等评分标准给出逐句标注
- 在本地离线环境下管理学习资料且不依赖云账号

## 场景标签

`知识库管理` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L9: An open-source, local-first AI learning workbench.
> L10: Integrates 13 native study apps operated directly by an autonomous study agent.
> L36: Conventional AI study workflows split context across browser chat tabs, PDF readers, lecture players, note editors,

## 星数曲线

```mermaid
xychart-beta
    title "helixnow/deep-student 星数(近 24 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 292 --> 514
    line [310, 312, 315, 318, 319, 320, 321, 324, 326, 328, 329, 340, 399, 451, 460, 466, 474, 481, 488, 486, 489, 493, 496, 496]
```

2026-11-12 310 → 2026-12-11 496（+186）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `cebd11de0cf6` · [字段定义](../../DATASET.md)*
