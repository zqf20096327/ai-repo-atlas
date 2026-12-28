# jueyi6/empstack

⭐ 8 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/jueyi6/empstack) · [官网](https://github.com/jueyi6/empstack#readme) · 个人维护

**为 Claude Code 用户提供工程工作流插件，节省 token**

一个 Claude Code 插件，安装后为工程任务提供五个阶段（Wayfind/Decide/Decompose/Build/Ship）的 24 个 playbook，并整合 pstack、Matt Pocock 的规划技能与 Microsoft TokenEconomizer。自带 hooks 实现循环拦截、完成检查、压缩交接、子代理模型路由，并按仓库学习裁剪未用工具，将一次 CLI 请求的 prompt token 从约 39,800 降到 18,000。当前为早期版本，仅在 Windows 上验证过；仅支持 Claude Code，不支持 Cursor 或其他厂商模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五个阶段 24 个 playbook 覆盖从决策到发布的工程流程
- TokenEconomizer 按仓库学习并停止加载未用工具以省 token
- 两级 loop guard 与 finish checks 自动拦截循环与未完成工作
- 子代理按任务自动路由模型与 effort，可在 switches.md 中固定

## 适用场景

- 在 Claude Code 中按标准工程流程处理多阶段任务
- 减少长会话的 token 消耗
- 将未完成工作通过 handoff 与压缩机制延续到后续会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: One plugin, installed once, that makes Claude Code work through a full engineering workflow and costs fewer tokens d
> L18: - **Every task gets a playbook.** The entry skill names one of five stages (Wayfind, Decide, Decompose, Build, Ship
> L44: It works in Claude Code only, not in Cursor or with other vendors' models.

## 星数曲线

```mermaid
xychart-beta
    title "jueyi6/empstack 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 10
    line [3, 4, 5, 7, 9, 8, 9, 8, 8]
```

2026-12-03 3 → 2026-12-28 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `206ecb85f680` · [字段定义](../../DATASET.md)*
