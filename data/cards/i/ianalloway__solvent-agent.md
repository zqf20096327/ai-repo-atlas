# ianalloway/solvent-agent

⭐ 115 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/ianalloway/solvent-agent) · [官网](https://huggingface.co/spaces/ianalloway/solvent-agent-demo) · 个人维护

**离线优先的 Python AI agent，模拟自融资研究业务的报价与支出管控**

SOLVENT 以 CLI 形式运行一个模拟的研究业务闭环：对每个任务先做利润门控报价（低于利润率下限则拒绝并给出反向报价），通过 Stripe（测试模式）收款、按支出策略支付供应商账单，并记录 P&L 与资产负债。默认无 API key 时以确定性 stub 离线运行；可选 extras 启用 Stripe 测试支付、FastAPI webhook、Telegram 机器人与 QR 配对。运行数据写入 ~/.solvent，SQLite 记账。附带基于其支出策略的 SpendAudit 基准研究。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 利润门控：报价前计算单位成本，低于利润率下限的任务不进入支付环节
- 支出策略沙箱：供应商白名单、单笔上限、24 小时滚动预算、最低现金储备
- 离线优先：无 key 时全部以确定性 stub 运行，Stripe 测试模式与 Nemotron 为可选
- 完整 CLI：报价、财务报表、漏斗统计、任务管理与诊断等十余个子命令

## 适用场景

- 在浏览器或终端离线体验完整 agent 业务闭环
- 研究如何给 agent 加上支出安全策略
- 基于其策略标注做 LLM 审计器评测（SpendAudit 基准）

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L28: > **Demo by default.** With no keys set, `solvent` runs an **offline, zero-key simulation** of the whole loop. Doll
> L104: Every job is **profit-gated before it starts**. Unprofitable work is declined without touching Stripe. Vendor paym
> L147: |**Analyst / reasoning**|NVIDIA Nemotron (Llama-3.1-Nemotron-Ultra)|`solvent/nemotron.py`|

## 星数曲线

```mermaid
xychart-beta
    title "ianalloway/solvent-agent 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-25", "2026-12-05"]
    y-axis "stars" 110 --> 116
    line [112, 111, 114, 115, 115]
```

2026-11-02 112 → 2026-12-05 115（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `bfda41b0adab` · [字段定义](../../DATASET.md)*
