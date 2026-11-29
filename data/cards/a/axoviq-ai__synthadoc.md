# axoviq-ai/synthadoc

⭐ 1,960 · Python · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/axoviq-ai/synthadoc) · [官网](https://axoviq.com/resources/synthadoc) · 组织维护

**面向个人与企业：把原始文档编译为可审计的本地结构化知识 wiki**

Python 工具，读取 PDF、表格、网页、视频、Word 等源文档，用 LLM 在摄取时将其合成为持久的 Markdown wiki：自动构建交叉引用、检测矛盾、标记孤儿页，每条声明附源文件行级引用，输出可在 Obsidian 或任意编辑器中直接使用。提供 CLI、Obsidian、Web UI 与 12 工具 MCP 服务器接口；九个对话式维护工作流（矛盾、孤儿、断链引用修复等）先预览 diff、确认后写入并可回滚；所有事件写入不可变审计库，含成本软警告与硬门槛。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 摄取时编译知识而非查询时检索，矛盾检测并标记 contradicted 状态
- 每条声明带 ^[file:L-L] 行级引用与引用忠实性按需检查
- 九个对话式维护工作流：diff 预览、人工确认、可回滚
- 不可变审计日志、3 层缓存与成本软警告/硬门槛

## 适用场景

- 把个人研究资料编译成可长期维护的本地 wiki
- 搭建需合规留存的部门级内部知识库
- 跨多个注册 wiki 统一提问并标注来源
- 通过 hooks 与 REST API 接入 CI/CD 流程

## 场景标签

`知识库管理` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L33: Synthadoc reads your raw source documents — PDFs, spreadsheets, PPTs, web pages, images, videos, Word files, TXTs, 
> L98: Most knowledge-management tools retrieve and summarize at query time. Synthadoc inverts this: it **compiles knowled
> L108: |Local-first|All data stays on your machine; localhost-only network binding; no cloud dependency except the LLM AP

## 星数曲线

```mermaid
xychart-beta
    title "axoviq-ai/synthadoc 星数(近 23 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 1521 --> 2079
    line [1574, 1577, 1578, 1615, 1650, 1688, 1725, 1567, 1957, 1997, 2018, 2031, 2030, 2031, 2032, 2033, 2002, 1999, 2001, 2003, 2002, 2001, 1960]
```

2026-10-27 1,574 → 2026-11-29 1,960（+386）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `37d794b28833` · [字段定义](../../DATASET.md)*
