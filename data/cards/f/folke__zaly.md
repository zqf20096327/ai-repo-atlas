# folke/zaly

⭐ 143 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/folke/zaly) · [官网](https://zaly.dev) · 个人维护

**面向开发者的终端编码 Agent，支持插件扩展与会话恢复**

一个运行于终端的编码 Agent 工具，核心特性包括 TypeScript 插件系统（可添加工具、动作、实时组件与自定义渲染）、长会话快速恢复、/tree 历史消息回访、上下文压缩与掩码后的全文会话检索、原生终端滚动回看、后台长任务、会话中切换模型与权限规则控制。采用 monorepo 多包结构（CLI、Agent 运行时、Provider 抽象、TUI 框架等），支持 zaly -p 非交互脚本调用与 --format 输出格式指定。MIT 许可，安装方式见入门指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TypeScript 插件可扩展 Agent 工具、UI 与渲染器
- 长会话快速恢复，掩码与压缩后仍可全文检索
- 会话中切换模型并用权限规则控制工具访问，Linux/macOS 提供 Shell 沙箱
- zaly -p 非交互模式与 --format 指定输出格式

## 适用场景

- 在终端中运行可扩展的编码 Agent 会话
- 长时间运行的编码任务中断后快速恢复上下文
- 通过脚本非交互调用编码 Agent 并指定输出格式

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: **Code your coding agent.** Instant resume, native terminal UI, and reactive
> L57: |`@zaly/cli`|The `zaly` terminal app: composer, actions, sessions, providers, permissions, and TUI wiring.|
> L58: |`@zaly/agent`|Agent runtime: session loop, tools, permissions, compaction, masking, tasks, and subagents.|

## 星数曲线

```mermaid
xychart-beta
    title "folke/zaly 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-15"]
    y-axis "stars" 142 --> 144
    line [143, 143]
```

2026-12-14 143 → 2026-12-15 143（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `5fe64bdc5300` · [字段定义](../../DATASET.md)*
