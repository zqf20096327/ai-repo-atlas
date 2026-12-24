# xuzhougeng/WispStudy

⭐ 121 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/xuzhougeng/WispStudy) · [官网](https://citebox.app/) · 个人维护 · 中文 README

**本地优先的科研文献管理阅读器：收集、筛选、提问与带引用写作**

以 Rust + GPUI 原生绘制（无 WebView/Electron）的桌面文献管理工具，支持多库管理、DOI/PMID 导入、BibTeX/RIS/EndNote/Zotero 导入与去重、引文图谱、检索与撤稿检查。AI 侧提供文献筛选建议（附原文证据句）、库内问答（引用可点击定位到 PDF 页码并高亮）、翻译与分节写作；需在设置中配置 Claude API 或 OpenAI 兼容端点。桌面应用处于 Alpha 阶段，数据以文件夹形式本地保存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地优先：无账号无云，每个库是一个独立文件夹
- AI 筛选给出建议、理由与逐字引用的原文证据，用户确认收录
- 问答引用可点击定位到 PDF 页码并高亮原句
- 支持 PubMed/Europe PMC/Crossref/arXiv 检索式保存与批量导入

## 适用场景

- 系统性文献综述的检索、批量导入与 AI 辅助筛选
- 向整个文献库或单篇论文提问并溯源到原文页码
- 分段撰写论文各部分并插入库内引用
- 从 Zotero/EndNote 迁移文献记录与 PDF 到本地库

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7:  A local-first literature library: collect, screen and read papers, and ask your library questions.
> L36: **💬 Answers carry sources, and the sources open.** Ask the whole library or a single paper. When the material is no
> L100: Asking, the library wizard, screening, translation and the model's sectioning on the Writing page need a model pro

## 星数曲线

```mermaid
xychart-beta
    title "xuzhougeng/WispStudy 星数(近 22 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 24 --> 129
    line [32, 35, 37, 41, 48, 58, 61, 62, 65, 70, 79, 81, 87, 91, 95, 97, 100, 105, 107, 114, 118, 121]
```

2026-11-26 32 → 2026-12-24 121（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `04e67ca6d03f` · [字段定义](../../DATASET.md)*
