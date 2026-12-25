# kamihork/agentfdr

⭐ 10 · JavaScript · MIT · 推送 2026-08-18 · [GitHub](https://github.com/kamihork/agentfdr) · [官网](https://kamihork.github.io/agentfdr/) · 个人维护

**本地编码 agent 会话的飞行记录分析器：事后剖析循环与 token 消耗**

读取 Claude Code 与 OpenAI Codex CLI 已写入本地的会话转录文件（~/.claude/projects/ 与 ~/.codex/sessions/），自动发现并生成可交互的时间线视图：每轮的工具调用、上下文构成、输出 token，自动标记工具循环、错误连击、上下文膨胀、token 尖峰、意图漂移等异常。支持全文搜索、逐轮剖析、子 agent 树、会话对比、成本估算、订阅用量聚合，以及实时会话看板（可经 tmux 发送指令/批准/中断）。零插桩、零云端、零配置，无运行时依赖（Node ≥18 标准库）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动发现并解析 Claude Code 与 Codex CLI 的本地会话转录，无需插桩
- 异常自动检测：工具循环、错误连击、上下文膨胀、token 尖峰、意图漂移等
- 实时看板按状态分组运行中的会话，tmux 会话可远程批准/拒绝/中断
- CI 门禁 agentfdr assert 按循环/token/成本阈值退出码 1

## 适用场景

- Claude Code 反复循环或偏离目标时，事后逐轮定位原因
- 统计各项目的订阅用量消耗并设置预算告警
- 在 CI 中对 agent 会话断言无循环、不超 token 预算
- 对比失败尝试与成功重试的差异

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5:  Flight data recorder for local coding agents.
> L23: That's the whole setup. Your sessions are already recorded — Claude Code writes a full transcript of every session 
> L35: - 🚨 **Anomaly detection** — tool loops, error streaks, context bloat, token spikes, cache thrash, file churn, inten

## 星数曲线

```mermaid
xychart-beta
    title "kamihork/agentfdr 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `97683d2b40dd` · [字段定义](../../DATASET.md)*
