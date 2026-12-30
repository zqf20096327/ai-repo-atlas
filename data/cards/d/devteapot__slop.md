# devteapot/slop

⭐ 14 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/devteapot/slop) · [官网](https://slopai.dev) · 组织维护

**让 AI 直接观察并操作应用状态的协议及多语言 SDK**

SLOP 定义了一个协议：应用暴露语义状态树，AI 可按深度订阅、接收 JSON Patch 增量更新，并通过挂在节点上的上下文 affordances 执行动作，辅以注意力提示与渐进披露控制上下文规模。仓库提供规范文档、TypeScript/Python/Go/Rust SDK、多框架适配器、Chrome 扩展、CLI、桌面示例，以及与 MCP 互操作的桥接指南和对比基准套件。README 自述版本 v0.2.0，并列出多用户、断线重连、背压、局域网发现等未实现限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语义状态树订阅与 JSON Patch 增量推送，支持变深查询与渐进披露
- 动作以 contextual affordances 形式挂在受影响节点上
- 提供 TypeScript/Python/Go/Rust 多语言 SDK 与多框架适配器
- 包含 MCP Apps 桥接指南与 SLOP vs MCP 对比基准套件

## 适用场景

- 为前端应用接入 AI agent，让 agent 读取实时应用状态
- 让 agent 在界面上下文中执行节点级动作而非盲调用工具
- 在 VS Code / Claude 等宿主中通过 MCP Apps 桥渲染 SLOP provider
- 跨语言验证同一 blueprint 的协议实现一致性

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: SLOP is a protocol that lets AI observe and interact with application state directly, with no screenshots, no scrapi
> L18: SLOP fills the gap: a standard way for apps to **publish what they are** so AI can **see before it acts**.
> L110: ## SDKs

## 星数曲线

```mermaid
xychart-beta
    title "devteapot/slop 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-30 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a640a53c179c` · [字段定义](../../DATASET.md)*
