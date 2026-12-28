# AskTheWay/dsh-jev-interceptor

⭐ 22 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/AskTheWay/dsh-jev-interceptor) · 个人维护 · 中文 README

**dsh Agent 工具调用风险的毫秒级分类与自动审批插件**

DeepSeek Harness 的插件，在每次工具调用前用 Jev（非生成式 System-1 决策模型）分类风险、不可逆性与注入嫌疑：高风险拒绝、中风险转人工、低风险可逆调用自动放行；所有异常情况降级回 dsh 默认行为。另接管 @session 快照的丢弃顺序，按消息价值而非 FIFO 排序。默认 shadow 模式先记录后执行，决策遥测可经 /jev-stats 聚合、/jev-calibrate 重放校准阈值，Web 面板可视化。安装方式为 dsh plugin add。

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

- 每次工具调用经 Jev 分类 risk/irreversibility/task-fit/injection（约 $0.00002/次）
- fail-closed：凭证缺失、超时、解析失败一律降级为 dsh 原生行为，从不自行 allow
- shadow 模式先行：记录反事实决策日志后再切换 enforce
- session-reference 行按消息价值排序替代 FIFO 丢弃（默认关闭）

## 适用场景

- 为 dsh Agent 的工具调用增加风险守门与人工升级
- 减少重复点击审批对话框同时保留高风险人工确认
- 检测并拦截疑似注入的工具调用与结果指令
- 为 @session 注入按语义价值保留错误堆栈等关键消息

## 场景标签

`网络安全` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: dsh plugin
> L12: > Your agent's most expensive habits: asking a poetry-writing LLM yes/no questions, and amputating your context by 
> L26: **What it does, in one breath:** before a tool call runs, Jev classifies its risk, irreversibility, task-fit, and i

## 星数曲线

```mermaid
xychart-beta
    title "AskTheWay/dsh-jev-interceptor 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-14", "2026-12-16", "2026-12-28"]
    y-axis "stars" 21 --> 37
    line [35, 36, 22, 22]
```

2026-11-29 35 → 2026-12-28 22（-13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7661f2360c1e` · [字段定义](../../DATASET.md)*
