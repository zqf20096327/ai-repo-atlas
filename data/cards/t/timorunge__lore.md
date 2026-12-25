# timorunge/lore

⭐ 20 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/timorunge/lore) · 个人维护

**本地知识库工具：90+格式文档索引，供终端搜索或经 MCP 供 AI 使用**

单二进制的本地知识库工具：从本地文件、URL、git 仓库、RSS、S3、YouTube（yt-dlp）、邮件、shell 命令及上游 MCP 服务器等 10 类来源摄取 90+ 格式文档，经 kreuzberg 抽取、结构化分块后建入嵌入式 Tantivy 全文索引。两种入口：终端 `lore search` 搜索，或 `lore serve` 经 MCP 向 AI 客户端暴露六个只读工具与资源。无云服务、无 API key、无遥测。LLM 增强为可选编译特性，开启后文档内容会发送至所配置的提供方。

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

- 单二进制，本地索引与搜索，无需网络与外部数据库（Tantivy）
- 经 MCP 提供六个只读工具与每主题/文档一个资源，支持 stdio 与 HTTP 两种传输
- 10 类来源、90+ 文档格式，支持增量更新与多知识库联邦搜索
- 可选 LLM 增强特性，支持 Ollama、Anthropic、OpenAI、Bedrock

## 适用场景

- 把项目 README、设计文档、ADR 索引后经 MCP 给 AI 助手提供项目上下文
- 离线搜索供应商文档、API 参考或内部 wiki
- 基于共享 git 仓库搭建无服务器的团队知识库
- 跨多个知识库执行联邦搜索

## 场景标签

`知识库管理` `RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: - **Two ways in**: Search from the terminal, or serve the same
> L151: Serve your knowledge base to AI assistants over the
> L168: Agents get six read-only tools (`lore_info`, `lore_list_topics`,

## 星数曲线

```mermaid
xychart-beta
    title "timorunge/lore 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-09 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1f28f00f8f38` · [字段定义](../../DATASET.md)*
