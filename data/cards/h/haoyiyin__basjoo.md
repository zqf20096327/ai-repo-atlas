# haoyiyin/basjoo

⭐ 169 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/haoyiyin/basjoo) · [官网](https://basjoo.de) · 个人维护 · 中文 README

**自托管 AI 客服平台：网站+文档变成可嵌入的支持代理**

将网站与文档转化为可嵌入任意站点的客服代理，并提供管理控制台。核心机制：按知识库独立组织检索（RAG），默认仅用 SQLite 的内置向量检索，可选 Qdrant/本地 TEI 嵌入等 Compose profile；13 个 LLM 提供商经同一配置接入，SSE 流式输出带来源引用；无 API key 时可切换 keyword 模式用人工整理的 Q&A 对作答。附带分析面板、人工接管、线索捕获、webhook。运行于单容器 Go 服务器，宣称无需 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个 LLM 提供商经一个 agent 配置接入，SSE 流式输出带来源引用
- 知识库独立于 agent 存在，支持爬取与文件上传两种摄取路径
- 无模型 key 的 keyword 回退模式（scripted 应答）
- 人工接管、回复宏、线索收件箱与七类签名 webhook

## 适用场景

- 把自己的网站和文档变成可嵌入的客服机器人
- 自托管部署，数据留存在自己服务器上的客服系统
- 为客服机器人配置人工接管与线索收集流程

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L15: Basjoo is a self-hosted AI customer-support platform: it turns a website plus a set of documents into a
> L58: - **Thirteen LLM providers** through one agent config: OpenAI-compatible, OpenAI native, Anthropic, Google
> L61: - **Streaming chat over SSE** with source citations, a first-token keepalive, per-visitor rate limits and a

## 星数曲线

```mermaid
xychart-beta
    title "haoyiyin/basjoo 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-22", "2026-12-30", "2027-01-01"]
    y-axis "stars" 167 --> 170
    line [168, 169, 168, 169, 169]
```

2026-12-03 168 → 2027-01-01 169（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `795f12db2fdd` · [字段定义](../../DATASET.md)*
