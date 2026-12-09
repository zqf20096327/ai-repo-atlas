# xuzhougeng/WispStudy

⭐ 70 · Rust · MIT · 推送 2026-12-08 · [GitHub](https://github.com/xuzhougeng/WispStudy) · [官网](https://citebox.app/) · 个人维护 · 中文 README

**本地优先的文献管理与 AI 辅助阅读写作桌面应用**

面向科研人员的本地优先文献工具：将文献收集、检索导入、筛选、精读与写作整合在一个 Rust + GPUI 原生桌面应用中，支持 PubMed/Europe PMC/Crossref/arXiv 查询保存与批量导入、Zotero 数据库导入、引文图谱、BibTeX/RIS/EndNote 等格式互转。AI 侧提供文献筛选建议（附原文引证）、对整个文库或单篇提问并给出可点击跳转的页码引用、翻译、以及按章节辅助或代写稿件并导出带批注/修订的 Word。需在设置中配置模型服务商，数据与 PDF 均存本地，MIT 许可，处于 Alpha 阶段。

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

- 本地优先：无账号无云，每个文库为独立文件夹，可整体备份或复制
- 筛选助手给出纳入建议、理由与逐字引用的原文证据，最终由用户确认
- 回答中的 [P3 p.5] 引用可点击，PDF 打开到对应页并高亮引文
- 纯 Rust/GPUI 绘制界面，无 WebView/Electron，PDF 由 hayro 纯 Rust 渲染

## 适用场景

- 批量导入检索结果并让 AI 协助初筛文献，自己做最终纳入决定
- 向整个文库提问并点开引用核对原文
- 按章节撰写论文，引用库内文献并导出带回批注的 Word 稿
- 团队通过共享文件夹或 wisp serve 协同维护同一文库与稿件

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7:  A local-first literature library: collect, screen and read papers, and ask your library questions.
> L34: **🐋 Import broadly first, then let the assistant help you screen.** Save search queries for PubMed, Europe PMC, Cro
> L100: Asking, the library wizard, screening, translation and the model's sectioning on the Writing page need a model pro

## 星数曲线

```mermaid
xychart-beta
    title "xuzhougeng/WispStudy 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09"]
    y-axis "stars" 29 --> 73
    line [32, 35, 37, 41, 48, 58, 61, 62, 65, 70]
```

2026-11-26 32 → 2026-12-09 70（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3ff456ca029e` · [字段定义](../../DATASET.md)*
