# realmorrisliu/nsh-ui-sdk

⭐ 31 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/realmorrisliu/nsh-ui-sdk) · [官网](https://realmorrisliu.github.io/nsh-ui-sdk/) · 个人维护

**为 Native Shell 应用提供的 Headless UI 组件库与语义 Agent 桥接**

面向 Native Shell（NSH）应用开发的 UI SDK：提供 TSX 与 Rust 两种接入方式，包含 18 个 headless 原语组件、行为库（焦点管理、选择、拖拽排序、模糊过滤）、契约测试工具，以及语义运行时 Agent Bridge（nsh-agent/0.3 协议）。Agent Bridge 让 agent 通过结构化语义状态读取与控制 UI，内置两步意图确认、带外宿主审批、secret/hidden 脱敏与 Release 构建 IPC 默认关闭等安全护栏。另提供可选的 MCP 服务器以连接外部 MCP 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 个 headless 原语（searchField、combobox、sortableList、dialog 等）与行为库
- 语义 Agent Bridge（nsh-agent/0.3 协议）支持结构化状态读取与 UI 控制
- fail-closed HMAC confirmToken 与带外 host approvalId 双层审批机制
- 可选 nsh-agent-mcp MCP 服务器，支持外部 MCP 客户端接入

## 适用场景

- 为 NSH 的 TSX 或 Rust 应用构建无样式约束的 UI 组件
- 让 agent 以语义方式检查和操作原生 Shell 应用界面
- 在 agent 自动化中嵌入人工确认与审批安全门

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Composable headless UI primitives, behaviors, contract testing, and a semantic runtime Agent Bridge (`nsh-agent/0.3`
> L91: - `nsh-ui-sdk/primitives` (18 headless primitives): `searchField`, `tabs`, `combobox`, `sortableList`, `menu`, `dia
> L114: `nsh-ui-sdk` is a **semantic runtime bridge** (structured state, `secret`/`hidden` redaction, single-use `confirmT

## 星数曲线

```mermaid
xychart-beta
    title "realmorrisliu/nsh-ui-sdk 星数(近 11 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 6 --> 33
    line [8, 21, 23, 27, 26, 27, 28, 29, 30, 31, 31]
```

2026-12-10 8 → 2026-12-31 31（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `597f60c37d43` · [字段定义](../../DATASET.md)*
