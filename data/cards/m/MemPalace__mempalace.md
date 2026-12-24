# MemPalace/mempalace

⭐ 61,132 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/MemPalace/mempalace) · [官网](http://mempalaceofficial.com/) · 组织维护

**本地优先的 AI 对话记忆库：逐字存储并用语义检索召回**

MemPalace 将对话历史按原文逐字存储并语义检索，不做摘要或改写；索引按项目/主题结构化为 wings/rooms/drawers，可范围化查询。检索后端可插拔（默认 ChromaDB，另有 sqlite/milvus/qdrant/pgvector 等），默认路径零 API 调用、数据不出本机。以 Python CLI、MCP stdio 服务器和 Docker 镜像分发，附 LongMemEval/LoCoMo 等基准命令与结果文件。面向需要为 AI 编码代理接入持久记忆的开发者；Android 原生安装暂不支持。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 19,146 位贡献者
- 涨星:近 1 天 **+19**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800
- 平台:LINUX / ANDROID · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 原文逐字存储 + 结构化索引（wings/rooms/drawers）而非摘要压缩
- 可插拔检索后端：ChromaDB 默认，支持 milvus/qdrant/pgvector/sqlite/rust 原生引擎
- MCP stdio/HTTP 服务器接入 Claude Code 等 MCP 客户端，Docker 镜像多架构（amd64+arm64）
- LongMemEval R@5 96.6%（无 LLM、无 API key），基准命令与结果随仓库可复现

## 适用场景

- 给 Claude Code/Gemini CLI 等编码代理接入本地长期记忆
- 在离线或隐私要求环境下存储和检索团队/个人会话记录
- 用共享 hub 让多个客户端连接同一记忆库
- 按项目范围化检索历史对话而非全库平铺搜索

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: MemPalace stores your conversation history as verbatim text and retrieves
> L28: The retrieval layer is pluggable. The current default is ChromaDB; the
> L127: Wire it into an MCP client (e.g. Claude Code) as a stdio server. Mount

## 星数曲线

```mermaid
xychart-beta
    title "MemPalace/mempalace 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 60630 --> 61163
    line [60674, 60698, 60730, 60743, 60756, 60766, 60793, 60802, 60813, 60831, 60849, 60870, 60892, 60904, 60915, 60927, 60931, 60945, 60953, 60982, 61013, 61036, 61049, 61065, 61085, 61119]
```

2026-11-25 60,674 → 2026-12-24 61,119（+445）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8c3a03ab1964` · [字段定义](../../DATASET.md)*
