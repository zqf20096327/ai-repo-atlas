# folke/zaly

⭐ 290 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/folke/zaly) · [官网](https://zaly.dev) · 个人维护

**为开发者提供可扩展的终端编程 agent**

zaly 是一个运行在终端的编码 agent 应用，采用原生 TUI，支持流式 Markdown 渲染、代码与 diff 高亮和自定义主题。核心机制包括：TypeScript 插件系统（可添加工具、动作、实时组件）、命令模板与技能、`/tree` 消息回溯、全量会话检索配合掩码与后台压缩、通过 Code Mode 以沙箱化 JavaScript 组合 MCP 工具调用、后台长时工具、会话中切换模型与权限规则，以及 `zaly -p` 非交互脚本化使用。包结构为 CLI/agent 运行时/provider 抽象/TUI 框架的 monorepo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TypeScript 插件可添加工具、动作、实时组件与自定义渲染器
- 长会话快速恢复，掩码与压缩后仍可全文检索会话
- Code Mode 在沙箱 JavaScript 中组合 MCP 工具调用并按权限规则执行
- 支持 Linux/macOS/Windows，脚本化非交互模式（zaly -p）

## 适用场景

- 在终端里进行长会话的编码 agent 协作
- 用插件和技能把重复工作流固化下来
- 通过脚本以非交互方式批量调用编码 agent
- 按权限规则控制工具访问并随时切换模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: **Code your coding agent.** Instant resume, native terminal UI, and reactive
> L60: |`@zaly/agent`|Agent runtime: session loop, tools, permissions, compaction, masking, tasks, and subagents.|

## 星数曲线

```mermaid
xychart-beta
    title "folke/zaly 星数(近 12 点)"
    x-axis ["2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 129 --> 304
    line [143, 144, 145, 147, 242, 273, 279, 281, 284, 288, 290, 290]
```

2026-12-14 143 → 2027-01-02 290（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9d61eaff9fdf` · [字段定义](../../DATASET.md)*
