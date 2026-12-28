# StarTrail-org/LEANN

⭐ 13,878 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/StarTrail-org/LEANN) · [官网](https://arxiv.org/abs/2506.08276) · 组织维护

**在个人笔记本上以极小存储运行私有 RAG 的向量数据库**

LEANN 是一个向量数据库与 RAG 工具集，基于图选择性重计算与度保持剪枝，按需计算嵌入而非全部存储，README 称在 6000 万文本块上以 6GB 索引替代 201GB 存储。提供 LeannBuilder/LeannSearcher/LeannChat 的 Python API 与 CLI，可索引文件系统、邮件、浏览器历史、微信/iMessage 聊天记录、代码库等数据源，并通过 MCP 服务器接入 Slack、Twitter 等实时数据；可作为语义搜索 MCP 服务接入 Claude Code。文本生成与嵌入支持多种 LLM 后端，数据可全部留在本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图选择性重计算机制，按需计算嵌入以缩减存储
- 支持 MCP，可作为 Claude Code 的语义搜索服务
- 索引 PDF/TXT/MD、邮件、聊天记录、代码库等多类数据源
- 生成与嵌入后端覆盖本地推理引擎及 OpenAI 兼容 API

## 适用场景

- 在笔记本上对个人文件、邮件、聊天记录做语义搜索
- 为编码 agent 提供代码库语义检索以替代关键词 grep
- 在无云成本前提下搭建全本地化的个人 RAG 问答

## 场景标签

`RAG` `向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L32: LEANN is an innovative vector database that democratizes personal AI. Transform your laptop into a powerful RAG sys
> L36: **Ready to RAG Everything?** Transform your laptop into a personal AI assistant that can semantic search your **fil
> L179: LEANN supports RAG on various data sources including documents (`.pdf`, `.txt`, `.md`), Apple Mail, Google Search 

## 星数曲线

```mermaid
xychart-beta
    title "StarTrail-org/LEANN 星数(近 23 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 13838 --> 13886
    line [13842, 13845, 13847, 13850, 13855, 13854, 13856, 13868, 13871, 13870, 13873, 13875, 13874, 13877, 13876, 13875, 13879, 13878, 13880, 13882, 13881, 13878, 13878]
```

2026-11-29 13,842 → 2026-12-28 13,878（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `1bf1b23be494` · [字段定义](../../DATASET.md)*
