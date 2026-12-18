# shredEngineer/Archive-Agent

⭐ 64 · Python · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/shredEngineer/Archive-Agent) · [官网](https://wilhelm.dev) · 个人维护

**命令行文件索引与 RAG 问答工具，自然语言检索本地文档**

面向本地文件档案的语义索引与检索工具：通过模式匹配选取文件（PDF/图片/Markdown/Office 文档等），经 OCR/AI 视觉解码、AI 分块、嵌入后写入本地 Qdrant 向量库，支持自然语言查询与基于行号/页码的溯源引用。内置 MCP server 供外部工具接入。AI 提供方可选 OpenAI、OpenRouter 或本地 Ollama/LM Studio。经 install.sh 安装，需 Docker 运行 Qdrant；README 仅列出 Ubuntu 测试配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地文件语义索引，写入本地 Qdrant 向量数据库
- 自动 OCR（strict/relaxed/auto 三种策略）与实体提取解码 PDF 和图片
- AI 分块带上下文头，chunk 映射到源文件行号/页码
- 内置 MCP server，支持 OpenAI/OpenRouter/Ollama/LM Studio 多提供方

## 适用场景

- 用自然语言检索本地文档并追溯到行号/页码
- 为 PDF 和图片档案批量建立可搜索索引
- 通过 MCP 将本地文件检索接入其他 AI 工具
- 用 Ollama/LM Studio 在本地完成全流程索引与查询

## 场景标签

`RAG` `文档问答` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L15: **Archive Agent** brings RAG to your command line and connects to your tools via MCP — it's *not* a chatbot.
> L20: - Files are split using semantic chunking with context headers and committed to a local database.
> L39: - Integrates with your workflow** via a built-in MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "shredEngineer/Archive-Agent 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-03", "2026-12-18"]
    y-axis "stars" 62 --> 65
    line [63, 64, 64]
```

2026-11-19 63 → 2026-12-18 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `cb1e4e485aa5` · [字段定义](../../DATASET.md)*
