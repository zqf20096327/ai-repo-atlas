# igormel81/genealogy-mcp

⭐ 34 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/igormel81/genealogy-mcp) · [官网](https://github.com/igormel81/genealogy-mcp#readme) · 个人维护

**把任意 MCP 助手变成家谱研究员的工具集：档案检索+GEDCOM 编辑**

一个 MCP 服务器，为 Claude、ChatGPT、Cursor 等 MCP 兼容助手提供家谱研究能力：收录 187 个覆盖 55 国的档案馆与数据库及其检索方法，提供 31 个工具（姓名变体与 9 种转写系统、儒略/希伯来/法国共和历、教堂斯拉夫数字、三种语言的亲属称谓、DNA 共享 cM 推断、证据核查规则、树审计）。可直接读取并原位编辑 MyHeritage/Ancestry/Gramps 等导出的 .ged 文件（改动前预览、保留副本），或对接 gene-archive 家族站点（校验、git 提交、重建站点）。本地运行，仅在执行在线搜索时访问对应站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 187 个档案馆/数据库与检索指南，覆盖 55 国
- 31 个工具：姓名转写、旧历法、教会历日期、DNA 亲属推断
- GEDCOM 原位编辑：仅改变动行、改动前预览、自动备份
- 研究项目记忆：来源引文、线索与搜索日志持久化

## 适用场景

- 让 AI 助手规划在哪里、如何查找某位祖先的记录
- 审计从 Ancestry/Gramps 导出的家谱树并生成待办清单
- 解读旧文献中的教会历日期与教会斯拉夫数字
- 把研究成果写回自己的 GEDCOM 家族树文件

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L13: An MCP server that turns Claude, ChatGPT, Cursor or any MCP-capable assistant into a
> L30: - **31 tools** for the real work of a genealogist: name variants and 9 transliteration systems, Daitch–Mokotoff,
> L41: - **Any assistant:** Claude Desktop (one-click install), Claude Code, ChatGPT, Cursor, VS Code, Windsurf, Cline.

## 星数曲线

```mermaid
xychart-beta
    title "igormel81/genealogy-mcp 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 14 --> 35
    line [15, 16, 17, 19, 20, 21, 22, 27, 28, 32, 34, 34]
```

2026-12-04 15 → 2027-01-02 34（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `e50f3b145347` · [字段定义](../../DATASET.md)*
