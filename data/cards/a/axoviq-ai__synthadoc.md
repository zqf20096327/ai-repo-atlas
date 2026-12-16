# axoviq-ai/synthadoc

⭐ 1,964 · Python · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/axoviq-ai/synthadoc) · [官网](https://axoviq.com/resources/synthadoc) · 组织维护

**把原始文档编译为本地结构化 wiki 的 LLM 知识引擎**

Synthadoc 在文档接入时用 LLM 将 PDF、表格、网页、视频等来源合成持久化的 Markdown wiki：自动构建交叉引用、检测矛盾、标记孤立页，每条论断带 ^[file:L-L] 行级引用。维护由九个对话式 agentic 工作流完成（diff 预览、确认写入、可回滚）；所有事件写入不可变 audit.db，支持成本软/硬阈值与 3 层缓存。提供 CLI、REST API、12 工具 MCP 服务器、Obsidian 插件与 Web UI 四类接口，仅 localhost 绑定，AGPL-3.0 许可。面向个人到企业的知识库场景。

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

- 接入时编译知识并检测矛盾，5 态生命周期（draft→active→contradicted/stale→archived）
- 每条论断带 ^[file:L-L] 引用，Obsidian Source Viewer 与引用忠实性检查
- 九个对话式维护工作流：diff 预览、确认写入、可回滚
- 审计轨迹 audit.db、成本软警告与硬门槛、3 层缓存

## 适用场景

- 把积累的 PDF/网页/会议记录维护成可持续更新的个人 wiki
- 团队或部门搭建必须本地运行、可审计的知识库
- 用 Obsidian 管理带引用溯源与矛盾检测的领域知识

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L33: Synthadoc reads your raw source documents — PDFs, spreadsheets, PPTs, web pages, images, videos, Word files, TXTs, 
> L108: |Local-first|All data stays on your machine; localhost-only network binding; no cloud dependency except the LLM AP
> L109: |Provider choice|LLM backends including free-tier Gemini and Groq, paid Anthropic/OpenAI/DeepSeek/MiniMax/Qwen (Da

## 星数曲线

```mermaid
xychart-beta
    title "axoviq-ai/synthadoc 星数(近 19 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1951 --> 2040
    line [2032, 2033, 2002, 1999, 2001, 2003, 2002, 2001, 1960, 1958, 1959, 1960, 1961, 1962, 1963, 1964, 1965, 1966, 1964]
```

2026-11-17 2,032 → 2026-12-16 1,964（-68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `5e861584e9a0` · [字段定义](../../DATASET.md)*
