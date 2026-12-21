# SlashSci/slashsci-library

⭐ 4 · 推送 2026-12-20 · [GitHub](https://github.com/SlashSci/slashsci-library) · [官网](https://slashsci.com/library/) · 组织维护 · 中文 README

**给科研人员的本地文献管理工具：块级解析、译读批注、Agent 可检索**

面向科研场景的文献管理应用，覆盖从论文导入到沉淀知识库的流程：PDF 按章节、公式、图表、参考文献做块级结构化解析，公式用 KaTeX 渲染；提供逐句对照译读、页边锚定批注（四色分类、双向溯源）、语料与术语库收录。支持 DOI/arXiv/PMCID 导入并联网匹配结构化全文。数据以 JSON/Markdown/XML 开放格式存于本机，SQLite 仅作索引；内置 MCP 服务，Claude Code 等 Agent 可直接检索库内文献；翻译与 AI 服务密钥由用户自管，接 Ollama 可完全离线。目前处于阿尔法内测，安装包需绑定内测码使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 块级全文解析：章节、公式、图表与参考文献按结构保留，KaTeX 渲染
- 页边锚定批注与双向溯源，笔记支持 Markdown 与 LaTeX
- 本地优先：全库以 JSON/Markdown/XML 开放格式存储，一键导出迁移
- 内置 MCP 服务，Claude Code 等 Agent 可直接检索文献库

## 适用场景

- 结构化精读论文并逐句翻译批注
- 在本机管理文献库并按学科自动归类检索
- 让 Claude Code 等 Agent 直接检索自己的文献库
- 完全离线环境下翻译与阅读文献

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10:  为 AI 时代重构的文献管理
> L61:  本地优先，为 Agent 而生 ：全库以开放格式存于本机，一键导出迁移；内置 MCP 服务，Claude Code 等 Agent 可直接检索
> L76: - **密钥自己保管**：翻译与 AI 服务的密钥只保存在你的电脑里，用哪一家由你决定；接 Ollama 可以完全离线。

## 星数曲线

```mermaid
xychart-beta
    title "SlashSci/slashsci-library 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-21"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-05 4 → 2026-12-21 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4b88ec33470f` · [字段定义](../../DATASET.md)*
