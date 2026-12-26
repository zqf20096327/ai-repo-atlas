# realmorrisliu/nsh-ui-sdk

⭐ 30 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/realmorrisliu/nsh-ui-sdk) · [官网](https://realmorrisliu.github.io/nsh-ui-sdk/) · 个人维护

**Native Shell 应用的 headless UI SDK 与语义 Agent 桥**

面向 Native Shell（NSH）应用开发的 SDK：提供 18 个 headless UI 原语、交互行为（焦点管理、拖拽、模糊过滤）、契约测试工具，以及语义 Agent Bridge（nsh-agent/0.3），把 UI 状态以结构化形式暴露给 agent，含 secret/hidden 脱敏、一次性 confirmToken、带外人工审批与 IPC 暴露策略。TSX 与 Rust 双入口，可选安装 MCP server 供外部 MCP 客户端接入；本身不合成鼠标键盘事件或截屏，需配合 nsh test --attach 做输入验证。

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

- 18 个 headless 原语（combobox、menu、dialog、tree、commandPalette 等）与行为/测试模块
- 语义 Agent Bridge：结构化状态、脱敏、HMAC confirmToken 与带外 host 审批
- 可选 MCP server（nsh-agent-mcp）供外部客户端接入
- TSX 零 Rust 工具链安装（nsh add），Rust 经 cargo add

## 适用场景

- 为 NSH TSX/Rust 应用构建带语义层的 UI 组件
- 让 agent 通过语义状态而非截屏控制应用界面
- 对不可信/远程 agent 强制带外人工审批
- 为 AI 编码 agent 提供 SKILL.md 规则与集成模式

## 场景标签

`Agent 框架` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: Composable headless UI primitives, behaviors, contract testing, and a semantic runtime Agent Bridge (`nsh-agent/0.3`
> L89: - `nsh-ui-sdk/agent`: `createAgent`, `AgentScope`, `WithAgent`, `useAgentBinding`, `REDACTED`
> L106: `nsh-ui-sdk` separates **two-step intent confirmation** from **out-of-band human approval** and enforces **release

## 星数曲线

```mermaid
xychart-beta
    title "realmorrisliu/nsh-ui-sdk 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 6 --> 32
    line [8, 21, 23, 27, 26, 27, 28, 29, 30, 30]
```

2026-12-10 8 → 2026-12-26 30（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `4dd069f81277` · [字段定义](../../DATASET.md)*
