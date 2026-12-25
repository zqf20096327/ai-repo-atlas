# SmartMobileHouse/fraud-decision-lab

⭐ 4 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/SmartMobileHouse/fraud-decision-lab) · [官网](https://smartmobilehouse.com/research/fraud-decision-lab/) · 组织维护

**支付欺诈甄别场景的 AI 决策模型与 XGBoost 可复现基准测试框架**

以统一特征 schema 和同一批合成/公开数据，对比 XGBoost、规则清单与多类零样本 AI 决策 API 在欺诈排序任务上的表现，产出带置信区间的 HTML 报告。面向欺诈风控团队与研究者，提供 uv/Docker 离线复现路径、存活成本护栏（--max-cost-usd）、运行重放校验与数据发布门控。限制：目标 Python 3.12、仅 macOS/Linux，非生产级欺诈系统，第三方数据集需自行获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一特征 schema 与同一批事务对比多类决策模型
- 离线 demo（make demo，无需 API key，约 5 秒）与无网络 Docker 运行
- 存活护栏：--allow-external-requests 与 --max-cost-usd 支出估算
- fraudlab replay 校验已保存运行的指标可复现性

## 适用场景

- 在固定审核预算下评估欺诈模型把多少欺诈排进前 1% 审核队列
- 复现并核查供应商声称的欺诈甄别能力
- 对比本地 XGBoost 与零样本决策 API 的延迟与成本

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  An open, reproducible benchmark of AI decision APIs against XGBoost for payment-fraud triage.
> L155: - [x] Adapters for TypeSafe Jev, OpenAI Decisions, Cloudflare Clef / Clef-flash and a structured-output LLM

## 星数曲线

```mermaid
xychart-beta
    title "SmartMobileHouse/fraud-decision-lab 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-19", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-06 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e539553cf008` · [字段定义](../../DATASET.md)*
