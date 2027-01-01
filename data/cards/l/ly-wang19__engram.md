# ly-wang19/engram

⭐ 29 · Python · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/ly-wang19/engram) · [官网](https://ly-wang19.github.io/engram/) · 个人维护 · 中文 README

**给 LLM agent 提供双时轴长期记忆的引擎**

Engram 为 LLM agent 提供跨会话的持久化、可审计记忆：写入路径在无 LLM 的快通道上无损记录会话，异步蒸馏原子事实与会话结论，按有效时间+事务时间双时轴追踪事实真值，用 supersedes 链在不抹除历史的前提下解决矛盾，并通过 5 信号混合检索输出带溯源标记的精简上下文。核心零硬依赖、离线可确定性运行，BGE/LiteLLM/LanceDB/FastAPI/MCP 作为可选 extras 接入；提供 MCP server、TypeScript SDK、OpenAI 兼容代理、会话监视器与本地管理控制台。附带评测 harness 与逐题 JSONL 日志供复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双时轴（valid time + transaction time）事实模型与非破坏性 supersedes 冲突链
- 5 信号混合检索（稠密、BM25、图邻近、时近、显著度）加分段交叉编码器重排
- 核心零硬依赖，无 API key 即可离线运行
- 内置 LongMemEval 评测 harness 与逐题 JSONL 日志

## 适用场景

- 为 agent 提供跨会话的长期记忆存取
- 接入 Claude Code/Codex/Cursor 自动摄取本地会话记录
- 按 as-of 时间点查询历史事实状态
- 自托管多租户记忆服务并审计记忆质量

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L20: **Engram** gives LLM agents durable, auditable memory across sessions: it records lossless episodes on a fast LLM-f
> L92: |7|**Zero-setup offline core & honest fallbacks**|`scripts/check_zero_setup.py`|Core has **zero hard dependencies**
> L126: Engram ships a unified multi-tenant service (`MemoryService`), an **MCP server**, a **TypeScript SDK** (`clients/t

## 星数曲线

```mermaid
xychart-beta
    title "ly-wang19/engram 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-20", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 24 --> 30
    line [25, 26, 27, 28, 29, 29]
```

2026-12-16 25 → 2027-01-01 29（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f993e895eb53` · [字段定义](../../DATASET.md)*
