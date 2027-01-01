# Recluse/HyperMnesia

⭐ 17 · Python · MIT · 推送 2026-11-18 · [GitHub](https://github.com/Recluse/HyperMnesia) · 个人维护

**给 AI 编码 agent 的自托管长期记忆：Postgres 存储 + MCP 工具**

基于 Postgres+pgvector 的自托管记忆服务，为 Claude Code 等编码 agent 提供两部分能力：仓库文档的 doc-RAG 检索与手写的 component→constraint 映射（通过 PreToolUse hook 在编辑前注入相关约束），以及双时间轴的个人记忆（supersede-not-overwrite、来源图谱、grounding 校验不过即拒答）。嵌入与重排可走 Ollama、TEI、LM Studio、llama.cpp、vLLM 等 OpenAI 兼容接口，无云端依赖。检索用 RRF 融合稠密与词法通道，可选 cross-encoder 重排。索引文档与记忆，不索引代码符号（建议搭配 LSP 类 MCP）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- component→constraint 映射经 PreToolUse hook 在编辑前确定性注入约束
- 混合检索：bge-m3 稠密 + tsvector 词法经 RRF 融合，可选 bge-reranker-v2-m3 重排
- 双时间轴个人记忆，含证据图谱、人工审核队列与 `<private>` 隐私剥离
- 不确定即弃答：记忆搜索超距离阈值则弃答，ingester 拒写空语料

## 适用场景

- 让编码 agent 在修改代码前自动获得该路径适用的架构约束
- 跨会话保留偏好、决策与事实，避免每次重新解释
- 把整目录 markdown 从每请求注入改为按需检索以降低 token 消耗
- 用行级安全控制记忆在私有与项目共享间的可见性

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L13: memory for AI coding agents — a
> L27: **Two interfaces, and they are not the same thing.** Search, the map and memory are exposed as
> L29: an edit, memory recalled per prompt, sessions captured — is a set of **Claude Code hooks**.

## 星数曲线

```mermaid
xychart-beta
    title "Recluse/HyperMnesia 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-03 17 → 2027-01-01 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d0f873a836df` · [字段定义](../../DATASET.md)*
