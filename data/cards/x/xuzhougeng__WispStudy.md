# xuzhougeng/WispStudy

⭐ 125 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/xuzhougeng/WispStudy) · [官网](https://citebox.app/) · 个人维护 · 中文 README

**本地优先的文献管理与阅读器：收集、筛选、提问并带引用写作**

用 Rust + GPUI 构建的桌面文献管理工具，覆盖导入（EndNote/Zotero/PDF/BibTeX/RIS）、组织、PDF 阅读、向整个文献库提问、辅助筛选与提取表格、在 Writing 页引用写作并导出为带引文的 Word 文件。本地优先：每个文献库是一个独立文件夹，无账号无云端。AI 部分包括筛选建议（附原文证据句）、可点击定位到 PDF 页码的带来源回答、图书馆向导起草检索式；需在设置中配置模型提供商。支持 MCP 服务器与命令行工具 wisp。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回答带 `[P3 p.5]` 式来源引用，点击可打开 PDF 定位到对应页并高亮
- 辅助筛选：助手逐篇给出建议、理由与原文证据句，用户确认纳入
- 支持 PubMed/Europe PMC/Crossref/arXiv 检索式保存与定时批量抓取
- 无 WebView/Electron，GPU 绘制；导出 Word 时按期刊样式生成引文

## 适用场景

- 把已有的 EndNote/Zotero 库或 PDF 堆迁入一个本地文献库
- 从研究主题出发批量检索并筛选文献做综述
- 写作时在光标处引用库内文献并导出 Word 交合作者
- 把阅读笔记导出到 Notion 或 Obsidian

## 场景标签

`知识库管理` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L7:  A local-first literature library: bring in the papers you have, or start from a search query; read, ask and write, 
> L126: Asking, the library wizard, screening, translation and the model's sectioning on the Writing page need a model pro

## 星数曲线

```mermaid
xychart-beta
    title "xuzhougeng/WispStudy 星数(近 23 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 33 --> 133
    line [41, 48, 58, 61, 62, 65, 70, 79, 81, 87, 91, 95, 97, 100, 105, 107, 114, 118, 121, 123, 124, 125, 125]
```

2026-11-30 41 → 2026-12-29 125（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6162930c194b` · [字段定义](../../DATASET.md)*
