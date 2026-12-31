# zaydmulani09/mnemo

⭐ 241 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/zaydmulani09/mnemo) · [官网](https://zaydmulani09.github.io/mnemo/) · 个人维护

**LLM 应用的本地记忆服务器：抽取实体存知识图谱，返回检索上下文**

用 Rust 编写的本地记忆服务器：接收文本后调用用户自配的 LLM 抽取实体、关系与摘要，以 SQLite 加内存 petgraph 存储，检索时走关键词匹配加图谱扩展并按权重排序，返回可直接粘贴进 system prompt 的 context_prompt。提供 Axum REST API、CLI 工具与 Python SDK（同步/异步客户端）。检索为关键词与图谱方式，不含嵌入，问题需与存储内容有共享词。LLM 不可达时文本仍可存储和搜索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实体抽取、去重合并、SQLite+petgraph 知识图谱存储
- 关键词+图谱扩展的排序检索，返回 context_prompt
- 支持 Ollama/OpenAI/Anthropic/自定义 OpenAI 兼容端点
- 提供 Docker 部署、cargo 构建、CLI 与 Python SDK

## 适用场景

- 给本地运行的 LLM 应用加跨会话记忆
- 自托管存储对话中的人物、工具、地点关系图谱
- 为下一次 prompt 自动生成上下文块

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: mnemo is a local memory server for LLM apps: send it text, it pulls out people, tools, places and how they relate us
> L65: Providers: Ollama, OpenAI, Anthropic, or any OpenAI-compatible URL (`MNEMO_LLM_PROVIDER` = `ollama`, `openai`, `ant

## 星数曲线

```mermaid
xychart-beta
    title "zaydmulani09/mnemo 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-15", "2026-12-30", "2026-12-31"]
    y-axis "stars" 238 --> 242
    line [239, 240, 241, 241]
```

2026-12-09 239 → 2026-12-31 241（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c615857fea57` · [字段定义](../../DATASET.md)*
