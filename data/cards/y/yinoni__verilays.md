# yinoni/verilays

⭐ 24 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/yinoni/verilays) · 个人维护

**核验 agent 声称成功写入的动作是否真的落库的开源工具**

Verilays 针对 agent 工具调用只返回成功、实际却未生效的问题：通过装饰器记录每个工具声称做的动作，再由后台 worker 以只读连接回读数据库或外部服务，输出 verified/mismatch/missing/failed/ambiguous 五类判定。支持 Postgres、MySQL、MongoDB、Google Calendar、Stripe、Mews、Cal.com，支持自定义 verify= 检查与事务装饰器配合。密钥仅保存变量名不保存值，worker 只读。以 pip 包加 Docker 双容器（动作存储 Postgres + worker）方式部署。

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

- 装饰器记录 agent 动作声明，worker 只读回读数据库核验
- 五类判定：verified/mismatch/missing/failed/ambiguous
- 内置 Postgres/MySQL/MongoDB/Google Calendar/Stripe/Mews/Cal.com 适配与自定义检查
- 密钥仅存变量名，worker 使用只读凭证

## 适用场景

- 核验预订类 agent 的写入是否真的落到数据库
- 审计支付类工具调用是否真正完成扣款
- 检测 agent 重试导致的重复写入（duplicate_window）

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: An agent's "done" is a self-report. Verilays is an open-source tool that checks your database to see if what the age
> L24: Your agent tells a customer "you're booked for Tuesday at 10:00". The tool returned success, the trace looks fine, 
> L66: Or skip the worker container and run the worker inside your agent: `verilays.init(dsn, worker_every=10)` checks pen

## 星数曲线

```mermaid
xychart-beta
    title "yinoni/verilays 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 8 --> 25
    line [9, 10, 11, 13, 17, 18, 19, 20, 21, 23, 24, 24]
```

2026-11-26 9 → 2026-12-25 24（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `16f9662b26aa` · [字段定义](../../DATASET.md)*
