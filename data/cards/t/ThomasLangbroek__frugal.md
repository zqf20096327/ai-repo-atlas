# ThomasLangbroek/frugal

⭐ 41 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ThomasLangbroek/frugal) · [官网](https://thomaslangbroek.github.io/frugal/) · 个人维护

**Claude Code 成本优化路由插件：子任务分流到最低可用模型**

以 Claude Code 插件形式分发，由一个路由技能、六个 agent 定义和两个 hook 组成，无框架、无运行时、无 API key。主模型充当路由器，按决策表把子任务派给 Haiku/Sonnet/Opus 等不同档位的 agent，仅在校验失败时逐级升级；确定性命令（grep/jq/git/terraform）可解决的任务不调用模型。通过 SessionStart/UserPromptSubmit/PreToolUse/SubagentStop 四级 hook 做策略注入、内联探索预算、高价档位拦截与预算恒温器，并将每次 worker 运行记录为 jsonl 指标，用 /frugal:router-stats 生成分档成本与节省报告。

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

- 按任务类型路由到 Haiku/Sonnet/Opus 分档 agent，失败才逐级升级
- 四级 hook 强制执行：策略注入、内联预算、高价档拦截、预算恒温器
- 本地 jsonl 指标与 /frugal:router-stats 成本/节省报告，数据不出本机
- 支持按项目路由规则与模型映射覆盖（.claude/routing-overrides.md、/frugal:models）

## 适用场景

- 降低 Claude Code 日常编码会话的 token 开销
- 为团队统一铺开低成本的 agent 任务分流策略
- 按会话预算控制支出并在超限前收到告警

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A cost-optimised agent router for Claude Code. Frugal teaches the main loop to send every sub-task to the cheapest e
> L11: The expensive reasoning model plans and judges; commodity work (locating files, extracting data, mechanical edits) 

## 星数曲线

```mermaid
xychart-beta
    title "ThomasLangbroek/frugal 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-12-04 41 → 2027-01-02 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d4a05c1bfe4c` · [字段定义](../../DATASET.md)*
