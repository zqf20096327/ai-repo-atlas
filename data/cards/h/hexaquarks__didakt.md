# hexaquarks/didakt

⭐ 152 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/hexaquarks/didakt) · [官网](https://didakt.vercel.app) · 个人维护

**在终端内检索、阅读和管理科研论文的工作区**

基于 Rust 终端 UI（ratatui）的科研论文工作区：从 OpenAlex、arXiv、DOAJ、Europe PMC 等 10 个文献数据源检索论文，在终端内渲染阅读 PDF，支持离线阅读、阅读进度跟踪、阅读队列与项目组织、引用追踪、导入 Zotero RDF 库与导出 RIS 书目，可撰写并导出 Markdown 笔记。附带 AI Chat 功能，可针对论文提问并跳转到被引用页面；终端不支持图形协议时自动退回纯文本。提供 Homebrew、Cargo、预编译包与源码四种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 10 个文献数据源检索论文，覆盖 26 个学科与 250 个子领域
- 终端内渲染 PDF，支持 Ghostty/Kitty/iTerm2/Windows Terminal 等多种图形协议及纯文本回退
- 阅读队列、项目组织、引用/被引追踪与 Zotero RDF 导入、RIS 导出
- AI Chat 针对论文提问并跳转引用页，附带页码出处

## 适用场景

- 不离开终端检索并阅读 arXiv 等来源的论文
- 组织个人阅读队列并按项目管理文献与笔记
- 阅读时向 AI 提问论文内容并核对引用页码
- 导入现有 Zotero 文献库并导出 RIS 书目

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L8: A terminal workspace for finding, reading and organizing research papers from multiple providers.
> L23: - Read saved PDFs offline, track your progress and organize papers into a reading queue and projects. Import a Zote
> L25: - Ask AI Chat about a paper and jump straight to cited pages.

## 星数曲线

```mermaid
xychart-beta
    title "hexaquarks/didakt 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 88 --> 157
    line [93, 152, 152]
```

2026-12-31 93 → 2027-01-02 152（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5d9a07d11e91` · [字段定义](../../DATASET.md)*
