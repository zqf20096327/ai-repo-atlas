# realmorrisliu/nsh-ui-sdk

⭐ 26 · Rust · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/realmorrisliu/nsh-ui-sdk) · [官网](https://realmorrisliu.github.io/nsh-ui-sdk/) · 个人维护

**为 Native Shell 提供无头 UI 组件与语义 Agent Bridge 的 SDK**

面向 Native Shell (NSH) 平台的开发 SDK，分两部分：仓库根是纯 TSX 的 nshm 包，提供 10 个无头 UI 原语（searchField/tabs/combobox 等）、行为状态机、契约测试工具与 AgentScope 集成，TSX 用户无需 Rust 工具链；crates/ 下是 Rust workspace（nsh-ui-agent、nsh-ui-behaviors、nsh-ui-nsh、nsh-agent-mcp），实现 nsh-agent/0.3 语义协议、两阶段 HMAC confirmToken IPC、[redacted] 掩码及 stdio-to-Unix-socket 的 MCP 服务器，使桌面/移动 Agent 应用可通过 nsh_snapshot/nsh_query/nsh_act 与 UI 交互。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个无头 TSX UI 原语，零 DOM 全局变量
- nsh-agent/0.3 语义 Agent Bridge：HMAC confirmToken 审批门、[redacted] 掩码、offPage 作用域
- nsh-agent-mcp：自动重连的 MCP stdio-to-Unix-socket 服务器（nsh_snapshot/nsh_query/nsh_act）
- 提供 SKILL.md 供 AI coding agent 使用，含契约测试与 golden fixtures

## 适用场景

- 为 Native Shell 应用构建可被 Agent 语义操控的无头 UI
- 让桌面/移动 Agent 通过 MCP 桥接读取快照、查询并执行 UI 动作
- 对 UI 原语行为做契约测试与断言

## 场景标签

 · 领域:开发工具/UI 框架

## 证据(README 行号)

> L3: Composable headless UI primitives, behaviors, contract testing, and a semantic runtime Agent Bridge (`nsh-agent/0.3`
> L86: - `crates/nsh-ui-agent`: Pure-Rust `nsh-agent/0.3` semantic Agent Bridge (`AgentRegistry`, `ActionContext`, multi-l
> L88: - `crates/nsh-ui-nsh`: `nsh-core 0.9.0` integration providing root bootstrap (`use_agent_root`), fail-closed IPC he

## 星数曲线

```mermaid
xychart-beta
    title "realmorrisliu/nsh-ui-sdk 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 7 --> 28
    line [8, 21, 23, 27, 26, 26]
```

2026-12-10 8 → 2026-12-19 26（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `8f60a8f1983f` · [字段定义](../../DATASET.md)*
