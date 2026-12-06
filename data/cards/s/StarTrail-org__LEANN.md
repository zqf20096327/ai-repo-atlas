# StarTrail-org/LEANN

⭐ 13,854 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/StarTrail-org/LEANN) · [官网](https://arxiv.org/abs/2506.08276) · 组织维护 · 中文 README

**笔记本上的省存储向量数据库：本地私有 RAG**

LEANN 是一个向量数据库与 RAG 工具集，通过基于图的选择性重计算与高保留度剪枝，在需要时按需计算嵌入而非全部存储，声明可节省 97% 存储空间。支持对文件系统、邮件、浏览记录、聊天记录（微信/iMessage）、agent 记忆等数据源建立索引并语义搜索；提供 LeannBuilder/LeannSearcher/LeannChat 的 Python API、CLI 与 MCP 服务（兼容 Claude Code）。生成与嵌入模型经 OpenAI 兼容接口接入，可对接本地推理引擎或云服务。安装走 PyPI（uv），亦可源码构建；macOS 15+ 预编译 wheel，Linux 源码构建需编译工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图式选择性重计算，按需计算嵌入以减少存储
- 数据源覆盖文件系统、邮件、微信/iMessage、浏览与聊天记录、MCP 实时数据
- 经 OpenAI 兼容接口对接 Ollama/LM Studio/vLLM 等本地引擎与多家云服务
- 提供 Python 声明式 API、CLI 与兼容 Claude Code 的语义搜索 MCP 服务

## 适用场景

- 在笔记本上对本地文档与聊天记录做离线语义搜索
- 为个人 AI 助手构建私有 RAG 知识库
- 给 Claude Code 提供代码库语义检索
- 在多台设备间迁移个人知识库索引

## 场景标签

`向量数据库` `RAG` `语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L32: LEANN is an innovative vector database that democratizes personal AI. Transform your laptop into a powerful RAG sys
> L179: LEANN supports RAG on various data sources including documents (`.pdf`, `.txt`, `.md`), Apple Mail, Google Search 
> L198:  🛠️ Supported LLM & Embedding Providers (via OpenAI Compatibility)

## 星数曲线

```mermaid
xychart-beta
    title "StarTrail-org/LEANN 星数(近 23 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 13025 --> 13930
    line [13100, 13779, 13789, 13792, 13795, 13797, 13799, 13801, 13803, 13806, 13805, 13808, 13811, 13813, 13816, 13843, 13842, 13845, 13847, 13850, 13855, 13854, 13854]
```

2026-11-06 13,100 → 2026-12-06 13,854（+754）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `867f43533b5f` · [字段定义](../../DATASET.md)*
