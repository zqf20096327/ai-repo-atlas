# potatohoney-p/potato_wiki_box

⭐ 19 · TypeScript · GPL-3.0 · 推送 2026-10-21 · [GitHub](https://github.com/potatohoney-p/potato_wiki_box) · 个人维护

**面向研究者的本地优先 AI 工作区：把资料转为可审阅的 Markdown 知识库**

potato box 是一个本地优先的桌面 AI 工作区（Tauri 2 + React + Rust），将文件、网页等来源导入为带 YAML frontmatter、wikilinks 和来源溯源的 Markdown 页面，并保留审核状态与操作历史。生成改动需经人工审核队列确认才落入项目；提供关键词/语义检索、知识图谱、project-grounded 聊天、深度研究、语义 lint 与 Knowledge Health 检查。项目为普通文件夹，兼容 Git、Obsidian 与任意编辑器；提供本地 API 与内置 MCP 服务器用于自动化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 来源导入为带 provenance 与审核队列的 Markdown 页面
- 语言模型/嵌入/解析/网页搜索四类 provider 独立配置，支持本地端点
- 内置 MCP 服务器与 localhost API（token 鉴权）用于自动化
- 版本化备份、SHA-256 清单校验与恢复到新目录

## 适用场景

- 把论文、网页、文档长期积累为可 diff、可迁移的知识库
- 审核 AI 生成页面后再写入项目，保留来源溯源
- 通过 MCP 或本地 API 在自动化流程中检索与维护知识库
- 在 Obsidian/Git 工作流中继续使用导入生成的知识页

## 场景标签

`知识库管理` `知识图谱` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7:  A local-first AI workspace built on Markdown, explicit provenance, and human review.
> L64: |Retrieval and reasoning|Keyword search, graph-aware retrieval, optional LanceDB vectors, explicit context budgets,
> L169: potato box is a Tauri 2 desktop application with a React 19/TypeScript frontend and a Rust backend. The frontend o

## 星数曲线

```mermaid
xychart-beta
    title "potatohoney-p/potato_wiki_box 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-11"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-04 19 → 2026-12-11 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0b2198c151e0` · [字段定义](../../DATASET.md)*
