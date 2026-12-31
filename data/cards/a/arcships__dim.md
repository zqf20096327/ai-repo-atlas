# arcships/dim

⭐ 709 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/arcships/dim) · [官网](https://dimagent.com) · 组织维护

**事件驱动时间线+全插件化运行时的通用 agent 范式**

Dim 是一个通用 agent 运行时：以事件驱动的 Timeline 连接 agent 的感知与行动，运行时完全由插件构成，插件可用 Rust、TypeScript 或 Python 编写，为 agent 添加新动作与使用时机描述。Rust alpha 版支持在会话内让 agent 为自己编写 TypeScript 工具插件并在同会话加载、编辑与热重载。提供终端 CLI、Web 工作区、App Server 与 ACP/MCP 接入，支持分支会话、read-only 权限模式与从源码构建。安装依赖 Node.js 22+ 的 npm 包，贡献代码需 Rust 工具链。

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

- 事件驱动 Timeline 与全插件化运行时，插件跨 Rust/TS/Python 三语言调用
- 会话内自写工具插件并热重载
- ACP 与 MCP 协议接入，read-only 权限与进程隔离
- 提供 CLI、Web 工作区与可嵌入的 Rust harness 库

## 适用场景

- 在终端里通过对话让 agent 探索与调查代码仓库
- 为 agent 扩展自定义工具插件并即时加载
- 将 agent harness 作为库嵌入自有应用

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Dim is a paradigm for general-purpose agents that grow into the environments they inhabit.**
> L11: An event-driven Timeline connects what an agent senses to what it does next. The runtime is built entirely from plu

## 星数曲线

```mermaid
xychart-beta
    title "arcships/dim 星数(近 15 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 678 --> 711
    line [680, 681, 682, 683, 682, 683, 686, 688, 690, 692, 693, 694, 696, 709, 709]
```

2026-12-05 680 → 2026-12-31 709（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8ddad1b98d36` · [字段定义](../../DATASET.md)*
