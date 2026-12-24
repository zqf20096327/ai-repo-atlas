# xuzhougeng/WispStudy

⭐ 121 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/xuzhougeng/WispStudy) · [官网](https://citebox.app/) · 个人维护 · 中文 README

**本地优先的文献管理阅读器：收文献、筛文献、问答与带引文写作**

面向科研人员的桌面文献管理工具，覆盖从导入、检索、筛选到阅读、提问、写作导出 Word 的完整流程。支持从 EndNote/Zotero 库或 PDF 批量导入并自动识别题录元数据，向 PubMed/Europe PMC/Crossref/arXiv 批量检索。AI 部分：向整个库或单篇提问并给出可点击定位到 PDF 页码的引用、辅助筛选并给出原文证据句、辅助信息抽取与分阶段写综述。Rust + GPUI 原生界面，无 WebView，数据全部留在本地文件夹。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先：无账号无云，每个库是一个独立文件夹
- 提问答案中的 [P3 p.5] 引用可点击打开 PDF 对应页
- 辅助筛选给出建议、理由与逐字引用的原文证据句
- Rust + GPUI 原生绘制，纯 Rust 渲染 PDF，无 Electron

## 适用场景

- 把散落的 EndNote/Zotero 库和 PDF 归整为一个本地文献库
- 从研究主题出发批量检索并用 AI 辅助筛选纳入文献
- 写论文时在光标处插入库内引文并导出带引文的 Word 稿件

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L42: 1. **Bring them in.** Drop an EndNote `.enl` library (with the PDFs it keeps), reference files downloaded anywhere 
> L126: Asking, the library wizard, screening, translation and the model's sectioning on the Writing page need a model pro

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d3b123228cba` · [字段定义](../../DATASET.md)*
