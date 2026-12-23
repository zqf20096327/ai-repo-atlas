# StarTrail-org/LEANN

⭐ 13,878 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/StarTrail-org/LEANN) · [官网](https://arxiv.org/abs/2506.08276) · 组织维护

**个人设备上的省存储向量索引库，为本地 RAG 提供检索与问答**

LEANN 是一个面向个人设备的向量数据库，通过图结构选择性重计算与高保持度剪枝，按需计算嵌入而非全量存储，宣称在传统方案基础上节省 97% 存储空间。提供 LeannBuilder/LeannSearcher/LeannChat 的 Python API 与 CLI，支持对文件系统、邮件、浏览器历史、聊天记录等数据源建索引，可作为 MCP 语义搜索服务接入 Claude Code。文本生成与嵌入支持 HuggingFace、Ollama、Anthropic 及任意 OpenAI 兼容 API。预编译 wheel 限定 macOS 15+，其他平台需源码构建（依赖 libomp、boost、protobuf、MKL 等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图结构选择性重计算：按需计算嵌入以减少存储占用
- 提供声明式 Python API 与 LeannChat 问答入口
- MCP 语义搜索服务，兼容 Claude Code
- 支持 Ollama、vLLM、llama.cpp 等本地推理引擎作为 OpenAI 兼容后端

## 适用场景

- 在笔记本上对邮件、聊天记录、浏览器历史建本地可搜索索引
- 为编码 agent 接入语义搜索 MCP 服务
- 零云端成本的本地私有 RAG 问答

## 场景标签

`向量数据库` `语义搜索` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L32: LEANN is an innovative vector database that democratizes personal AI. Transform your laptop into a powerful RAG sys
> L171: from leann import LeannBuilder, LeannSearcher, LeannChat
> L185: LEANN supports many LLM providers for text generation (HuggingFace, Ollama, Anthropic, and Any OpenAI compatible A

## 星数曲线

```mermaid
xychart-beta
    title "StarTrail-org/LEANN 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 13801 --> 13886
    line [13808, 13811, 13813, 13816, 13843, 13842, 13845, 13847, 13850, 13855, 13854, 13856, 13868, 13871, 13870, 13873, 13875, 13874, 13877, 13876, 13875, 13879, 13878]
```

2026-11-24 13,808 → 2026-12-23 13,878（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `ad6b2d1dc42d` · [字段定义](../../DATASET.md)*
