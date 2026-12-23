# xuzhougeng/WispStudy

⭐ 118 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/xuzhougeng/WispStudy) · [官网](https://citebox.app/) · 个人维护 · 中文 README

**本地优先的文献管理阅读器：收录筛选文献并问询自己的库**

用 Rust + GPUI 编写的本地文献管理桌面应用（Windows/macOS/Linux），每个文献库是一个文件夹，无账号无云端。功能覆盖 DOI/PMID/PDF 收录、BibTeX/RIS/EndNote 导入、Zotero 数据库迁移、筛选、引文图谱与笔记。AI 部分：助手按文本证据给出筛选建议、对全库或单篇问答并给出可点击跳转 PDF 定位的引用、翻译、以及分节写作与批注式修改。问答、筛选、翻译等需在设置中配置模型服务端点。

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

- 问答引用可点击跳转 PDF 对应页并高亮原句
- 筛选建议附逐字引用的原文证据，收录决定由用户确认
- GPUI 原生绘制，无 WebView/Electron，PDF 由纯 Rust 渲染
- 本地优先：无账号无云端，文献库为独立可备份文件夹

## 适用场景

- 批量导入检索结果后让助手辅助筛选纳入文献
- 向自己的文献库提问并核验引用出处
- 分节撰写论文并引用库内文献原句
- 从 Zotero/EndNote 迁移文献与引文字段

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7:  A local-first literature library: collect, screen and read papers, and ask your library questions.
> L36: **💬 Answers carry sources, and the sources open.** Ask the whole library or a single paper. When the material is no
> L100: Asking, the library wizard, screening, translation and the model's sectioning on the Writing page need a model pro

## 星数曲线

```mermaid
xychart-beta
    title "xuzhougeng/WispStudy 星数(近 21 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 24 --> 126
    line [32, 35, 37, 41, 48, 58, 61, 62, 65, 70, 79, 81, 87, 91, 95, 97, 100, 105, 107, 114, 118]
```

2026-11-26 32 → 2026-12-23 118（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8fb65a9505d5` · [字段定义](../../DATASET.md)*
