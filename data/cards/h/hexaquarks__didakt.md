# hexaquarks/didakt

⭐ 152 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/hexaquarks/didakt) · [官网](https://didakt.vercel.app) · 个人维护

**面向科研人员的终端论文检索、PDF 阅读与文献组织工作台**

基于 Rust/ratatui 的跨平台终端应用：聚合 10 个学术数据源（OpenAlex、arXiv、DOAJ、Europe PMC 等）检索数百万篇论文，内置终端 PDF 渲染阅读器（依赖 MuPDF 的 mutool，无图形支持的终端自动降级为文本），支持阅读队列、项目组织、引文追踪、Zotero RDF 导入与 RIS 导出、Markdown 笔记写作。附加 AI Chat 功能可针对论文提问并跳转到引用页码，带页码出处。安装途径覆盖 Homebrew、Cargo 源码编译与 GitHub Releases 二进制包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 10 个学术数据源，覆盖 26 个研究领域与 250 个子学科
- 终端内 PDF 渲染阅读，无图形协议时自动降级为可搜索文本
- AI Chat 针对论文提问并附带页码引用可跳转
- 支持 Zotero RDF 导入、RIS 参考文献导出与 Markdown 笔记

## 适用场景

- 不离开终端完成论文检索、阅读与文献管理
- 为课题项目组织阅读队列并导出参考文献
- 对论文中的图表通过 AI 对话获取带页码出处的解释

## 场景标签

`知识库管理` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L8: A terminal workspace for finding, reading and organizing research papers from multiple providers.
> L25: - Ask AI Chat about a paper and jump straight to cited pages.
> L44: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "hexaquarks/didakt 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 88 --> 157
    line [93, 152]
```

2026-12-31 93 → 2027-01-01 152（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d76619fedd52` · [字段定义](../../DATASET.md)*
