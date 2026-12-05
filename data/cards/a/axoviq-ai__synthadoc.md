# axoviq-ai/synthadoc

⭐ 1,960 · Python · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/axoviq-ai/synthadoc) · [官网](https://axoviq.com/resources/synthadoc) · 组织维护

**把原始文档编译为结构化本地 wiki 的 LLM 知识引擎**

读取 PDF、表格、PPT、网页、音视频等源文档，调用 LLM 在摄取阶段将其合成为持久化的 Markdown wiki：自动构建交叉引用、检测矛盾、标记孤立页，每条声明附行级出处引用。提供 CLI、Obsidian 插件、Web UI、REST API 与 12 工具 MCP server 五种接口，内置审计日志、成本阈值、九种对话式维护工作流与三层缓存。AGPL-3.0 许可，数据本地存储，仅 localhost 绑定。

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

- 摄取时编译为 wiki，每条声明带 ^[file:L-L] 行级引用
- 九种对话式维护工作流：矛盾/孤立页/断链引用解析，diff 预览可回滚
- 不可变 audit.db 审计日志与软警告/硬门限成本控制
- 多后端：Gemini/Anthropic/DeepSeek/Ollama 等，无需云账户

## 适用场景

- 为个人或团队把散落的文档沉淀成可检索、带出处的知识库
- 企业内部搭建合规敏感、数据不外传的知识平台
- 长期维护 wiki：自动检测矛盾、过期页并修复引用

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L33: Synthadoc reads your raw source documents — PDFs, spreadsheets, PPTs, web pages, images, videos, Word files, TXTs, 
> L109: |Provider choice|LLM backends including free-tier Gemini and Groq, paid Anthropic/OpenAI/DeepSeek/MiniMax/Qwen (Da

## 星数曲线

```mermaid
xychart-beta
    title "axoviq-ai/synthadoc 星数(近 20 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05"]
    y-axis "stars" 1521 --> 2079
    line [1725, 1567, 1957, 1997, 2018, 2031, 2030, 2031, 2032, 2033, 2002, 1999, 2001, 2003, 2002, 2001, 1960, 1958, 1959, 1960]
```

2026-11-02 1,725 → 2026-12-05 1,960（+235）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `a7df224d37fc` · [字段定义](../../DATASET.md)*
