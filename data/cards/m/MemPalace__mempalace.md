# MemPalace/mempalace

⭐ 61,036 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/MemPalace/mempalace) · [官网](http://mempalaceofficial.com/) · 组织维护

**给 AI agent 提供本地化长期记忆的 MCP 记忆服务器**

以逐字文本存储对话与项目内容，不做摘要或改写，用语义检索取回；索引按人物/项目（wings）、主题（rooms）分层，可限定范围搜索。检索后端可插拔，默认 ChromaDB，另支持 sqlite_exact、rust_exact、Milvus、Qdrant、pgvector。以 CLI 与 MCP stdio 服务器形式提供，可接入 Claude Code、Gemini CLI 等客户端；数据默认留在本地，嵌入模型（minilm/embeddinggemma）首次调用时下载。基准数字由仓库内脚本复现，重排序阶段需外接 LLM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 19,146 位贡献者
- 涨星:近 1 天 **+19**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800
- 平台:LINUX / ANDROID · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 逐字存储 + 语义检索，raw 模式全程无 LLM、无 API key
- 可插拔存储后端：ChromaDB/SQLite/Rust 原生引擎/Milvus/Qdrant/pgvector
- 以 MCP stdio 服务器接入 Claude Code 等客户端，支持 Docker 镜像与 SSH 远程 stdio
- LongMemEval/LoCoMo 等基准结果附复现命令与逐题结果文件

## 适用场景

- 给 Claude Code 等编码 agent 挂上可跨会话保留的本地记忆
- 在团队内通过 HTTP 共享服务器或 shared-brain hub 共用同一记忆库
- 离线、无云环境下检索历史对话与项目资料

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L127: Wire it into an MCP client (e.g. Claude Code) as a stdio server. Mount
> L196: ## Storage backends

## 星数曲线

```mermaid
xychart-beta
    title "MemPalace/mempalace 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 60590 --> 61051
    line [60628, 60642, 60648, 60661, 60674, 60698, 60730, 60743, 60756, 60766, 60793, 60802, 60813, 60831, 60849, 60870, 60892, 60904, 60915, 60927, 60931, 60945, 60953, 60982, 61013]
```

2026-11-20 60,628 → 2026-12-19 61,013（+385）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d838200d36f7` · [字段定义](../../DATASET.md)*
