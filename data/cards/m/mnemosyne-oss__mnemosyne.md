# mnemosyne-oss/mnemosyne

⭐ 3,767 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/mnemosyne-oss/mnemosyne) · [官网](https://mnemosyne.site) · 组织维护

**给 AI Agent 提供零云端本地记忆层的 Python 库**

面向任意 Agent 框架（Claude Code、Cursor、Codex、OpenWebUI 等）的通用记忆层，以 SQLite 单文件为存储底座，pip 一条命令安装、无外部服务依赖。核心机制为 BEAM 三层记忆：TTL 驱逐的工作记忆、sqlite-vec + FTS5 混合检索的情景记忆、带版本链的时序知识图谱；混合打分为向量相似度 + FTS5 排名 + 重要度加权，向量以二值化压缩在 SQLite 内做 Hamming 距离检索。内置 MCP 服务器（stdio/SSE）与 Python SDK，支持可选端到端加密的双向同步。基准分数注明了判定模型差异且部分历史数字已撤回。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BEAM 三层记忆：工作记忆/情景记忆/时序知识图谱，均存于单个 SQLite 文件
- 内置 MCP 服务器（stdio/SSE）与 Python SDK，支持 8+ 个 Agent 平台接入
- 二值化向量压缩（384 维 float32 → 48 字节），无需外部向量数据库
- 可选客户端加密的双向同步（Fernet/PyNaCl），无遥测

## 适用场景

- 给 Claude Code/Cursor 等 MCP 客户端接入本地持久记忆
- 在 Python Agent 中通过 remember/recall API 存取用户偏好与事实
- 无云端依赖的离线/私有化部署场景管理 Agent 记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: **Mnemosyne** is a universal, Hermes-first memory layer that works with any agent framework (Claude Code, Cursor, C
> L34: |**Any MCP client**|MCP (stdio/SSE)|One config line|
> L165: - **Working memory** -- Hot context, auto-injected before LLM calls, TTL-based eviction

## 星数曲线

```mermaid
xychart-beta
    title "mnemosyne-oss/mnemosyne 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3593 --> 3782
    line [3608, 3617, 3625, 3632, 3638, 3643, 3653, 3662, 3666, 3673, 3678, 3684, 3688, 3691, 3694, 3707, 3711, 3713, 3716, 3720, 3730, 3742, 3747, 3753, 3758, 3767, 3767]
```

2026-11-08 3,608 → 2026-12-08 3,767（+159）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f3a1f551341a` · [字段定义](../../DATASET.md)*
