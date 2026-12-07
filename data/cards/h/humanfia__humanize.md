# humanfia/humanize

⭐ 467 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/humanfia/humanize) · [官网](https://humanfia.ai/humanize/) · 个人维护

**为 coding agent 多实例调度分配模型与预算的基础设施**

Humanize（hmz）定位为运行 agent flow 的基础设施：调度多个 nous（harness+账号+模型+effort 组合），为每个 agent 提供本机、SSH、容器或集群环境，按整体预算控制开销并保存可恢复、可追溯的运行记录。自身不内置任何 flow，flow 从 flowverse 安装或自写。CLI 需 Python 3.12+、uv 与已登录的 coding agent CLI；另提供 macOS/Windows 桌面版与 Web 界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 调度多个 nous，支持重试与逐级 fallback
- agent 环境覆盖本机/SSH/容器/集群，整体预算控制
- 运行记录支持恢复与追踪
- 提供 CLI、Web 界面与桌面安装包

## 适用场景

- 用多个 coding agent 并行/接力完成同一任务
- 按预算控制 agent 集群的任务开销
- 需要可恢复、可追溯的长时 agent 流程

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: Humanize is infrastructure, not a flow. A flow is a Python program that says what to ask and of
> L8: whom; Humanize is what it runs on. It schedules the many different nous a flow asks for -- a
> L35: Humanize CLI needs Python 3.12 or newer, uv, and a coding agent

## 星数曲线

```mermaid
xychart-beta
    title "humanfia/humanize 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 335 --> 479
    line [347, 390, 395, 398, 400, 404, 407, 408, 411, 413, 414, 418, 423, 428, 436, 439, 444, 445, 446, 449, 452, 458, 463, 467, 467]
```

2026-11-07 347 → 2026-12-07 467（+120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `9eb334a91e9f` · [字段定义](../../DATASET.md)*
