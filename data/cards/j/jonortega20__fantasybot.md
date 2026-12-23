# jonortega20/fantasybot

⭐ 31 · Python · 推送 2026-12-12 · [GitHub](https://github.com/jonortega20/fantasybot) · 个人维护

**LALIGA Fantasy 自主代理：读盘、决策并自动操作阵容与出价**

连接 LALIGA Fantasy 非官方 API 与 futbolfantasy.com 外部数据源，读取阵容、市场与身价趋势，并执行竞拍、出售、解约条款与阵容设置。核心为确定性规则代理（纯 Python 标准库实现，无需 LLM），可选接入 Hermes Agent 运行时作为 LLM 大脑（带持久记忆、cron 调度），并提供本地 Web UI 通过 SSE 实时监督代理的读取、决策与执行动作，动作写入 events.jsonl 事件流。需 Google OAuth 两步登录获取 24 小时 token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性代理可独立运行（--execute 自主排阵与出价），LLM 仅可选
- Hermes 集成提供 LLM 大脑、持久记忆与自注册 cron 提醒
- Web UI（watch）通过 SSE 实时渲染代理动作时间线，绑定 127.0.0.1
- 临近市场截止的延迟出价计划（bid-plan + cron），避免提前暴露出价

## 适用场景

- 自动管理我的 LALIGA Fantasy 阵容与市场出价
- 在 VPS 或树莓派上让代理全天候自主运营球队
- 实时监督代理的每次读取、决策与交易动作

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L66: ## Autonomous agent (Hermes)
> L118: > This applies to the **deterministic agent** (`fantasybot agent`). When it's
> L5: trends, and to operate (bid, sell, buyout clauses, set your lineup).

## 星数曲线

```mermaid
xychart-beta
    title "jonortega20/fantasybot 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-21", "2026-12-23"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-24 30 → 2026-12-23 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0783e8621943` · [字段定义](../../DATASET.md)*
