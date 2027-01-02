# realmorrisliu/nsh-ui-sdk

⭐ 31 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/realmorrisliu/nsh-ui-sdk) · [官网](https://realmorrisliu.github.io/nsh-ui-sdk/) · 个人维护

**为 Native Shell 应用提供 headless UI 与语义 Agent Bridge 的 SDK**

面向 Native Shell（NSH）应用的 TSX/Rust SDK：提供 18 个 headless UI 原语（tabs、combobox、menu、dialog 等）、行为库（焦点管理、选择、拖拽）、契约测试工具，以及 `nsh-agent/0.3` 语义运行时桥接，使 agent 能以结构化状态读取与操控 UI。安全机制包括 HMAC confirmToken 两步意图确认、带外宿主人工审批（approvalId）与 debug/release IPC 暴露策略。TSX 路径无需 Rust 工具链；可选安装 MCP server 以连接外部 MCP 客户端。SDK 本身不合成系统级指针/键盘事件，不截屏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 个 headless UI 原语与 behaviors 行为库，TSX/Rust 双端导出
- nsh-agent/0.3 语义桥接：结构化状态、secret/hidden 脱敏、observe() 流
- fail-closed HMAC confirmToken 与带外宿主审批 approvalId 安全模型
- 可选 MCP server（nsh-agent-mcp）连接外部 MCP 客户端

## 适用场景

- 为 NSH 应用构建可被 agent 语义操控的界面
- 让 AI coding agent 按 SKILL.md 规则生成 NSH TSX 代码
- 对 agent 控制的 UI 做契约测试与运行时验证
- 需要人工审批门的 agent 两步确认流程

## 场景标签

 · 领域:开发框架/UI SDK

## 证据(README 行号)

> L3: Composable headless UI primitives, behaviors, contract testing, and a semantic runtime Agent Bridge (`nsh-agent/0.3`
> L7: - **TSX apps** (NSH 0.12+): `nsh add github:realmorrisliu/nsh-ui-sdk`. No Rust toolchain required.
> L8: - **Rust apps** (nsh-core 0.12.0): `cargo add nsh-ui-sdk`. One dependency provides the UI parts, behaviors and agent

## 星数曲线

```mermaid
xychart-beta
    title "realmorrisliu/nsh-ui-sdk 星数(近 11 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 6 --> 33
    line [8, 21, 23, 27, 26, 27, 28, 29, 30, 31, 31]
```

2026-12-10 8 → 2027-01-02 31（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2d61ab410b88` · [字段定义](../../DATASET.md)*
