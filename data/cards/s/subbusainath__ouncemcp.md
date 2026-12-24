# subbusainath/ouncemcp

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/subbusainath/ouncemcp) · [官网](https://subbusainath.github.io/ouncemcp/) · 个人维护

**给开发者构建对 agent 友好的 MCP 服务器/客户端的 Python 框架**

基于 FastMCP 与官方 MCP Python SDK 的 Python 框架，用于构建面向 agent 的 MCP 服务器与客户端：为工具定义、启动目录和每次结果设置 token 预算并在 CI 中检查，目录过大时自动切换为 search-then-call 发现模式，默认返回精简结果并支持分页、截断说明与大结果句柄；写操作带幂等与人工审批，调用有截止时间、有界重试与策略控制。当前为 pre-1.0，1.0 API 已冻结，待外部安全评审后发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 工具定义、启动目录与每结果的 token 预算检查（ouncemcp check 可接入 CI）
- 目录超预算时自动切换 search-then-call 发现模式
- 安全写：幂等写入、人工审批、截止时间与有界重试
- 可审计任意 MCP 服务器（ouncemcp audit），eval/bench/trace 子命令

## 适用场景

- 为 agent 构建低 token 消耗的 MCP 服务器
- 把已有 FastMCP 服务器包装为带预算与安全策略的版本
- 用任务套件与安全探针对 MCP 服务器做评测

## 场景标签

`Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Every token counts.** OunceMCP is a framework for building Model Context Protocol (MCP) servers and clients that 
> L21: - **Context budgets:** token limits for tool definitions, the startup catalog, and each result, checked in CI.
> L88: `ouncemcp audit` is the optional command for measuring any server. `ouncemcp eval` runs task suites, with the repla

## 星数曲线

```mermaid
xychart-beta
    title "subbusainath/ouncemcp 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e9dd899bce88` · [字段定义](../../DATASET.md)*
