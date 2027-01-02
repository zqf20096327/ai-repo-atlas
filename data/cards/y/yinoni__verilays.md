# yinoni/verilays

⭐ 24 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/yinoni/verilays) · 个人维护

**校验 agent 声称的数据库写入是否真实发生的审计工具**

Verilays 记录每个 agent 工具声称的写入结果，再从用户自己的数据库读回比对，标记 verified/mismatch/missing/failed/ambiguous 五种状态。提供 check_now=True 在 agent 进程内最多 2 秒的即时检查，可在下一次模型调用前将纠错备注注入对话；后台 worker 持续核验并按配置的 webhook 告警。支持 Postgres、MySQL、MongoDB、Google Calendar、Stripe、Mews 六类动作的装饰器接入，经 LangChain middleware 或自建循环收集结果。要求 Python 与 Docker；凭证仅保存变量名，worker 只读。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 装饰器声明式接入：声明表/字段/lookup 后自动读回比对
- check_now=True 在下一次模型调用前注入纠错备注（≤2 秒）
- 五种判定状态与 worker 持续核验 + webhook 告警
- 支持 Postgres/MySQL/MongoDB/Google Calendar/Stripe/Mews 六类动作

## 适用场景

- agent 预订/下单后核验数据确实写入了数据库
- 拦截工具返回 success 但实际未落库的 agent 行为
- 回溯检查 agent 过去 7 天的动作核验报告

## 场景标签

 · 领域:LLM 基础设施/Agent 可观测性

## 证据(README 行号)

> L5: An agent's "done" is a self-report. Verilays is an open-source tool that checks your database to see if what the age
> L24: Your agent tells a customer "you're booked for Tuesday at 10:00". The tool returned success, the trace looks fine, 
> L57: **LangChain** (`pip install "verilays[langgraph]"`). The middleware collects outcomes and adds the note for you.

## 星数曲线

```mermaid
xychart-beta
    title "yinoni/verilays 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2027-01-02"]
    y-axis "stars" 10 --> 25
    line [11, 13, 17, 18, 19, 20, 21, 23, 24, 24]
```

2026-12-04 11 → 2027-01-02 24（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e72870b3b352` · [字段定义](../../DATASET.md)*
