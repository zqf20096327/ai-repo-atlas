# xuzhougeng/WispStudy

⭐ 131 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/xuzhougeng/WispStudy) · [官网](https://citebox.app/) · 个人维护 · 中文 README

**面向研究者的本地优先文献管理阅读工具，支持 AI 辅助筛选与写作**

以 Rust + GPUI 原生绘制的桌面文献管理器（Windows/macOS/Linux），每座文献库是本地一个文件夹，无账号无云端。支持从 EndNote、Zotero 本地库、PDF/EPUB/BibTeX 等导入，检索 PubMed、Europe PMC、Crossref、arXiv；助手对候选文献逐篇给出纳入建议与原文引用句，用户确认后入库。写作页可在光标处引用库内文献并导出带引文的 Word 文件；提问页的回答带 `[P3 p.5]` 式定位引用，可点击打开 PDF 对应页。包内附带 `wisp` 命令行与 MCP server。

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

- 本地优先：每座文献库为独立文件夹，无账号、无云端
- 助手逐篇筛选并给出原文逐字引用作为证据，用户逐一确认
- 回答中的 `[P3 p.5]` 引用可点击，PDF 定位到该页并高亮原句
- 导出按期刊样式排版的 Word 文件，引文可写成 EndNote/Zotero 可识别格式

## 适用场景

- 把已有的 EndNote/Zotero 库和散落 PDF 导入统一阅读与管理
- 从研究主题出发检索并筛选文献，撰写综述与论文
- 向整座文献库提问并获得可定位到 PDF 页码的回答
- 在 Word 协作流程中与使用 EndNote/Zotero 的合作者衔接

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7:  A local-first literature library: bring in the papers you have, or start from a search query; read, ask and write, 
> L48: 2. **Screen.** What was fetched waits under Screening: the assistant reads every paper and gives a suggestion, a re
> L62: **💬 Answers carry sources, and the sources open.** Ask the whole library or a single paper. When the material is no

## 星数曲线

```mermaid
xychart-beta
    title "xuzhougeng/WispStudy 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 51 --> 138
    line [58, 61, 62, 65, 70, 79, 81, 87, 91, 95, 97, 100, 105, 107, 114, 118, 121, 123, 124, 125, 128, 131, 131]
```

2026-12-03 58 → 2027-01-01 131（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c6fccc54408d` · [字段定义](../../DATASET.md)*
