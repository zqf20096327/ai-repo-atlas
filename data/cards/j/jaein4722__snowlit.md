# jaein4722/snowlit

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/jaein4722/snowlit) · [官网](https://jaein4722.github.io/snowlit/) · 个人维护

**本地运行的 AI 论文阅读器，为 LaTeX 研究者生成精确 BibTeX**

面向用 LaTeX 写作的科研人员的本地优先论文阅读器：文献数据来自 dblp、Crossref 与 arXiv（非 AI 生成），由代码统一渲染为一种 BibTeX 风格，引用键一经设置不再变更，支持导入已有 .bib 并导出文件夹或整库。阅读辅助包括摘要、全文问答（带页码引用）、选区解释与翻译、AI 高亮等，AI 连接可按功能选择。提供 macOS/Windows/Linux 桌面应用与 Python 包（可无屏运行、开放 MCP 接口），论文以纯文件形式存储在本地文件夹。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 文献数据来自 dblp/Crossref/arXiv，代码渲染统一 BibTeX 风格
- 摘要、翻译、全文问答带 [p.N] 页码引用与 AI 高亮
- 支持 ChatGPT 登录、Claude Code CLI、Anthropic API、OpenRouter 及 OpenAI 兼容端点
- snowlit mcp 向编码 agent 开放检索、阅读与总结工具

## 适用场景

- 读论文时按页码引用核对 AI 解释
- 为 LaTeX 论文直接粘贴可靠的 BibTeX 条目
- 把已有 .bib 库迁移到本地文件式管理
- 让 Claude Code 等 agent 检索和总结自己的文献库

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L23: Snowlit runs on your own computer, keeps your papers as plain files in a folder you choose, and lights
> L27: - **Exact BibTeX, every time.** Bibliographic data comes from dblp, Crossref and arXiv, never from an
> L133: - 3-line and detailed summaries, and questions over the whole paper with `[p.N]` page citations.

## 星数曲线

```mermaid
xychart-beta
    title "jaein4722/snowlit 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `b0d4e5cb358a` · [字段定义](../../DATASET.md)*
