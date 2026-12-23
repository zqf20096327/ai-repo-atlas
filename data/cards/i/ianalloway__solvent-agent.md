# ianalloway/solvent-agent

⭐ 117 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ianalloway/solvent-agent) · [官网](https://huggingface.co/spaces/ianalloway/solvent-agent-demo) · 个人维护

**离线优先的 Python agent：模拟经营一个有盈亏约束的研究业务**

以 CLI 形式运行的自主业务模拟 agent：每个任务先核算成本再报价，利润率低于下限时拒单并给出反向报价；收款走 Stripe（默认离线桩），支出受供应商白名单、单笔上限、24 小时滚动预算与现金储备等策略约束。核心仅用 Python 标准库，无 API key 时全程以确定性桩离线运行；Stripe 测试模式、NVIDIA Nemotron 推理为可选开启。附带 SQLite 财务账本、HTML 仪表盘、FastAPI 任务服务与 Telegram 通道。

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

- 利润门槛（margin gate）：低于利润率的任务在触及 Stripe 前拒单并给出反向报价
- 支出策略护栏：白名单、单笔上限、24h 滚动预算、现金储备、负 ROI 拒付，模型调用先预留最大成本
- SQLite 财务账本生成利润表、单位经济与 HTML 仪表盘，支持 CSV/JSON 导出
- 零依赖离线优先：无 key 时用确定性桩跑通完整闭环，第三方功能为可选 extras

## 适用场景

- 无真实资金演示带支付与支出护栏的 agent 业务闭环
- 作为 SpendAudit 基准的支出策略标签来源研究 LLM 审计
- 离线环境（无 API key）运行 agent 全流程演示

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A Python agent that runs a tiny research business: it quotes each job against its own costs, gets paid through Str
> L34: - **Spend policy guardrails.** Every payment is screened against a vendor allowlist, a per-transaction cap, a rolli
> L157: |**Analyst / reasoning**|NVIDIA Nemotron (Llama-3.1-Nemotron-Ultra)|`solvent/nemotron.py`|

## 星数曲线

```mermaid
xychart-beta
    title "ianalloway/solvent-agent 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-15", "2026-12-21", "2026-12-23"]
    y-axis "stars" 113 --> 118
    line [114, 115, 116, 117, 117]
```

2026-11-24 114 → 2026-12-23 117（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `6532be1742b0` · [字段定义](../../DATASET.md)*
