# NANDHAKRISHNANNK/gmi

⭐ 32 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/NANDHAKRISHNANNK/gmi) · 个人维护

**为 AI agent 提供可审计、可回滚的记忆治理层**

GMI 是面向 AI agent 的记忆治理层：为每条事实提供逻辑键哈希、双时态历史、HMAC 签名策略、溯源与防篡改审计链（append-only DB trigger）、按角色的字段级脱敏，以及隔离与补偿性恢复流程。通过 REST（FastAPI）、MCP 服务器与 Python SDK 暴露同一治理核心的八个工具，后端为 Postgres+pgvector，默认使用离线确定性嵌入，无需下载模型即可启动。要求 Python 3.13+。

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

## 能力要点

- 双时态记忆查询（valid_from/valid_to + 系统时间）
- 防篡改审计回执链与隔离→审批→恢复流程
- MCP + REST + Python SDK 三接口同一治理核心
- 默认确定性嵌入离线运行，无模型下载

## 适用场景

- 企业多 agent 场景下按租户/角色管控记忆读写
- 记忆被污染时做影响预览、隔离审批并恢复
- 审计 agent 记忆的来源与时间有效性

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: > **Audit-grade, bitemporal, reversible memory governance for AI agents.**
> L116: `gmi.api.mcp.create_mcp_server(service)` exposes the same eight governed tools over MCP (`memory_commit`, `memory_

## 星数曲线

```mermaid
xychart-beta
    title "NANDHAKRISHNANNK/gmi 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 21
    line [5, 20, 20]
```

2026-12-31 5 → 2027-01-02 20（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a93a8b55a108` · [字段定义](../../DATASET.md)*
