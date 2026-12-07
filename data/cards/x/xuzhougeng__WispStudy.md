# xuzhougeng/WispStudy

⭐ 65 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/xuzhougeng/WispStudy) · [官网](https://citebox.app/) · 个人维护 · 中文 README

**面向科研人员的本地优先文献管理与 AI 辅助阅读写作工具**

以 Rust + GPUI 原生绘制的文献管理桌面应用：支持从 PubMed、Europe PMC、Crossref、arXiv 保存检索式批量导入，导入 Zotero 数据库与 BibTeX/RIS/EndNote 等参考文献格式；提供引文图谱、去重、标签笔记与撤稿检查。AI 部分包括文献筛选建议（附原文引用证据）、对全库或单篇提问（答案带可点击定位到 PDF 页码的出处）、标题摘要翻译、按章节写作并生成 Word 修订与 CRediT/AI-use 声明。内置 CLI 与 MCP 服务器（wisp mcp）。数据全部存本地，每个库是一个文件夹。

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

- 本地优先：无账号无云端，每个库是独立文件夹可整体备份
- 筛选与提问答案附原文引用，点击出处直接打开 PDF 对应页并高亮
- GPU 原生渲染，无 WebView/Electron，PDF 由纯 Rust 库 hayro 渲染
- 多人协作写作：段落作者记录、签名变更提案、支持同步盘或 wisp serve 共库

## 适用场景

- 批量导入检索结果，让助手辅助文献纳入/排除筛选
- 向整个文献库提问并跳转到原文出处核验
- 分章节撰写论文并在写作时引用库内文献原句
- 从 Zotero 迁移文献并用引文图谱补齐遗漏文献

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7:  A local-first literature library: collect, screen and read papers, and ask your library questions.
> L36: **💬 Answers carry sources, and the sources open.** Ask the whole library or a single paper. When the material is no
> L100: Asking, the library wizard, screening, translation and the model's sectioning on the Writing page need a model pro

## 星数曲线

```mermaid
xychart-beta
    title "xuzhougeng/WispStudy 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 29 --> 68
    line [32, 35, 37, 41, 48, 58, 61, 62, 65, 65]
```

2026-11-26 32 → 2026-12-07 65（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a0e336717b41` · [字段定义](../../DATASET.md)*
