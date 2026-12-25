# xuzhougeng/WispStudy

⭐ 121 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/xuzhougeng/WispStudy) · [官网](https://citebox.app/) · 个人维护 · 中文 README

**本地优先的文献管理与阅读器，内置 AI 问答与写作辅助**

本地优先的科研文献工具：导入 PDF、BibTeX、RIS、EndNote 库或本地 Zotero 数据库，组织、阅读与批注文献；AI 部分包括库级/单篇问答（回答带可点击的页码出处）、文献筛选建议（附原文引用句与理由，由用户确认）、批量信息抽取表格、题录草拟检索式及翻译。写作页面支持光标处插入引用并导出带期刊样式的 Word 文稿。每库为一个文件夹、无账号无云同步；需要模型供应商才可用 AI 功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 问答回答带 [P3 p.5] 式出处，点击打开 PDF 对应页并高亮
- 筛选建议附原文逐字引用句，纳入与否由用户确认
- Rust + GPUI 原生绘制，无 WebView/Electron，PDF 由纯 Rust 渲染
- 支持 PubMed/Europe PMC/Crossref/arXiv 检索式草拟与定时更新

## 适用场景

- 从检索式开始完成一个主题的文献筛选与综述写作
- 把 EndNote/Zotero 旧库迁入本地优先的文献管理工具
- 向自己的文献库提问并核验出处后写入论文引用

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7:  A local-first literature library: bring in the papers you have, or start from a search query; read, ask and write, 
> L126: Asking, the library wizard, screening, translation and the model's sectioning on the Writing page need a model pro
> L58: **🔒 Local-first: the papers are yours.** No account, no cloud. Each library is its own folder under the data direct

## 星数曲线

```mermaid
xychart-beta
    title "xuzhougeng/WispStudy 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 24 --> 129
    line [32, 35, 37, 41, 48, 58, 61, 62, 65, 70, 79, 81, 87, 91, 95, 97, 100, 105, 107, 114, 118, 121, 121]
```

2026-11-26 32 → 2026-12-25 121（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `cb6e407b4899` · [字段定义](../../DATASET.md)*
