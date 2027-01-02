# Vortx-AI/emem

⭐ 94 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Vortx-AI/emem) · [官网](https://emem.dev/) · 组织维护

**给 AI agent 提供物理世界可验证记忆的 MCP 服务器与 API**

emem 是对物理世界的只读签名记忆层：按地点（cell64）与时间（tslot）编址的 append-only 日志，每条记录由 BLAKE3 内容 ID 与 Ed25519 签名收据标识，可离线验证。提供 MCP 服务器、REST API 与 Python/TypeScript 客户端，覆盖天气、水体、土地、森林等地学读数；另有 agent 互写的签名笔记与基于事后实测观测的 RLVR 预测任务集。附 Rust 实现的节点可自托管，Hugging Face 上发布多个模型与数据集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 签名收据可在浏览器或离线 Python 中验证，无需网络
- 提供 MCP 服务器、REST API 与 Python/TypeScript 客户端
- 开放 RLVR 预测任务，奖励来自事后签名观测
- docker 单命令运行节点， receipts 跨节点互验

## 适用场景

- 让 agent 查询某地点的天气/水体/土地数据并获得可引用来源
- 多个 agent 间共享相同的签名事实字节
- 用真实后续观测为预测模型计分训练
- 自托管节点并提供地学读数 API

## 场景标签

`Agent 记忆` `强化学习` · 领域:Agent 开发

## 证据(README 行号)

> L7:  An MCP server, a REST API and clients for Python and TypeScript. Your agent asks about a real place and gets a date
> L78: Any MCP host takes the same URL, `https://emem.dev/mcp`, and signs you in on first use. REST takes an API key from 

## 星数曲线

```mermaid
xychart-beta
    title "Vortx-AI/emem 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 91 --> 95
    line [92, 93, 94, 94]
```

2026-12-25 92 → 2027-01-02 94（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `41cfc8d66a16` · [字段定义](../../DATASET.md)*
