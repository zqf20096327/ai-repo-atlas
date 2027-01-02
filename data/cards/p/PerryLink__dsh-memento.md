# PerryLink/dsh-memento

⭐ 149 · JavaScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/PerryLink/dsh-memento) · [官网](https://www.npmjs.com/package/dsh-memento) · 个人维护 · 中文 README

**给 DeepSeek Harness 代理加跨会话记忆的插件**

面向 DeepSeek Harness 的社区插件，提供 `ctx.memory` 能力接缝：模型与用户跨会话共享记忆，默认落盘本地 SQLite（node:sqlite、WAL、0600 权限），可选 JSON 后端。核心机制包括 user/agent 双轨 × user-global/workspace 双层的硬字符预算、`writePolicy`（ask/auto/off）服务内审批门、审计日志、冻结快照注入与任务感知召回。带 `/memory` 斜杠命令集、Web UI 抽屉面板、默认只读的 stdio MCP 服务器，以及 mem0 / hermes-memory-md / claude-code-memory-md 适配器。要求 DSH >=0.3.0-rc.4 与 Node 特定版本，与 DeepSeek 官方无关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双轨双层硬字符预算，超限返回 BUDGET_EXCEEDED，防止提示词膨胀
- writePolicy 审批门与审计日志，敏感内容强制脱敏审批拦截
- 冻结快照注入、任务感知召回与可选向量检索
- 默认只读 stdio MCP 服务器跨客户端桥接本地记忆库

## 适用场景

- 长周期开发任务中让代理记住项目约定与个人偏好
- 需要逐次审批或批量审批控制模型写入记忆的团队
- 通过 MCP 让多个客户端只读共享同一份本地记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L24: 长周期开发任务中，模型每次新开会话都会忘记项目约定与个人偏好；但如果任由模型无节制自动写入记忆，又会迅速导致系统提示词膨胀、脏数据污染与不可追溯的隐蔽篡改。`dsh-memento` 为 DeepSeek Harness 提供有界
> L27: - **服务内审批门与可审计写入**：通过 `writePolicy`（`ask` / `auto` / `off`）统一把关每次落盘；支持 `ctx.memory.propose()` 提案总线与 `0.7.0` 新增的 `Ba
> L34: 1. **受控写入与审批门**：模型调用 `memory` 工具、用户输入 `/memory` 命令或外部触发 `ctx.memory.propose()` 时，先经字符预算预检与服务内审批门（`writePolicy`），通过后

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-memento 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-25", "2026-12-28", "2027-01-02"]
    y-axis "stars" 146 --> 150
    line [147, 148, 149, 149]
```

2026-12-04 147 → 2027-01-02 149（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `bc0dcf5e7d77` · [字段定义](../../DATASET.md)*
