# timorunge/lore

⭐ 20 · Rust · MIT · 推送 2026-12-09 · [GitHub](https://github.com/timorunge/lore) · 个人维护

**本地知识库 CLI：索引 90+ 格式文档，经 MCP 供 AI 助手检索**

单二进制的本地知识库工具：从本地文件、URL、git 仓库、RSS、S3、YouTube（经 yt-dlp）、邮件等 10 类来源摄取 90+ 种文档格式，经 kreuzberg 解析、按结构分块，用内嵌 Tantivy 建立全文索引，无外部服务与 API key。两种消费方式：终端 `lore search` 检索；`lore serve` 经 MCP 提供六个只读工具与资源给 AI 助手。可选 `llm` 特性启用文档富化，支持 Ollama/Anthropic/OpenAI/Bedrock；OCR 特性需 cmake。Windows 经 WSL 或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 类来源、90+ 文档格式摄取，内嵌 Tantivy 全文索引，无外部服务
- MCP 服务器提供六个只读工具与可浏览资源，支持 stdio 与 Streamable HTTP
- 多知识库联邦检索：多个 -c 配置在查询时合并结果
- 增量更新与可恢复摄取，数据全部存储在本地 .lore/store

## 适用场景

- 把项目 README、设计文档、ADR 索引后经 MCP 给 AI 编码助手提供上下文
- 离线检索供应商文档、API 参考与内部 wiki
- 团队指向共享 git 文档仓库，各自本地构建知识库
- 为敏感数据选择本地 Ollama 做 LLM 富化，避免内容外发

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: A local knowledge base you can search from the terminal or serve to
> L74: lore serve                    # or serve to agents over MCP
> L148: Serve your knowledge base to AI assistants over the
> L254: - **10 source types** -- local files, URLs, git repos, sitemaps, RSS/Atom

## 星数曲线

```mermaid
xychart-beta
    title "timorunge/lore 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-09 20 → 2026-12-10 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1bf1659f8555` · [字段定义](../../DATASET.md)*
