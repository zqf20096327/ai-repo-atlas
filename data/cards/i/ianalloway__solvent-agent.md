# ianalloway/solvent-agent

⭐ 116 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ianalloway/solvent-agent) · [官网](https://huggingface.co/spaces/ianalloway/solvent-agent-demo) · 个人维护

**离线优先的 Python agent：模拟经营一个研究业务，亏损单自动拒接**

以 CLI 交付的自主 agent，模拟一个小型研究业务的完整经营闭环：对每个任务先核算成本再报价，低于利润底线或最小订单额即拒绝并给出还价；收款走 Stripe test-mode Payment Links/Checkout，付款用 Stripe Issuing 虚拟卡，所有支付经供应商白名单、单笔上限、24 小时滚动预算与现金储备等策略筛查。核心仅用 Python 标准库，无密钥时以确定性 stub 离线运行；Nemotron 推理与 Stripe 测试模式为可选启用。附 SQLite 财务报表、HTML 仪表盘及 SpendAudit 基准。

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

- 利润门槛前置：报价前核算成本，亏损单拒绝并附还价
- 支出策略护栏：白名单、单笔上限、24h 滚动预算、现金储备、负 ROI 规则
- 离线零依赖：核心仅标准库，无 API key 时整循环以 stub 运行
- SQLite 金库输出利润表、单位经济、runway 与 HTML 仪表盘

## 适用场景

- 无真实资金下模拟 agent 的完整收付款经营流程
- 研究/复现 SpendAudit 支出审计基准
- 演示支出护栏策略与利润门控机制
- 接入 Stripe 测试模式与本地 OpenAI 兼容模型做实验

## 场景标签

`工作流自动化` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L28: > **Demo by default.** With no keys set, `solvent` runs an **offline, zero-key simulation** of the whole loop. Doll
> L38: - **Offline first.** The core uses only the standard library. With no keys, the whole loop runs on deterministic st
> L157: |**Analyst / reasoning**|NVIDIA Nemotron (Llama-3.1-Nemotron-Ultra)|`solvent/nemotron.py`|

## 星数曲线

```mermaid
xychart-beta
    title "ianalloway/solvent-agent 星数(近 4 点)"
    x-axis ["2026-11-17", "2026-11-25", "2026-12-15", "2026-12-16"]
    y-axis "stars" 113 --> 117
    line [114, 115, 116, 116]
```

2026-11-17 114 → 2026-12-16 116（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e73019869565` · [字段定义](../../DATASET.md)*
