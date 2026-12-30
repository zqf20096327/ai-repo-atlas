# cairndev-sh/cairn

⭐ 16 · Python · Apache-2.0 · 推送 2026-11-05 · [GitHub](https://github.com/cairndev-sh/cairn) · [官网](https://cairndev.sh/) · 组织维护

**治理层工具：让 AI/ML 流水线在预算、审批与审计下运行**

cairn 将微调、评估、晋升、部署等 AI/ML 工作封装为受治理的命令：执行前做成本上限检查，按声明式策略规则把关，高风险操作暂停等待人工审批，并以哈希链式 append-only 日志记录每次运行的输入、执行者与决策。引擎与领域逻辑分离，领域功能以独立的 pack wheel 安装，包括数据集准备与基于 SSH 的 LoRA/QLoRA 微调。开源部分含引擎、cairn CLI、API 服务器与客户端，Apache 2.0 协议，支持自托管；Web 控制台与 GPU 托管算子属 cairn-platform。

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

- 预算上限、策略门、人工审批与篡改可见审计贯穿每条流水线
- holdout 门拒绝与测试集共享行的训练数据版本
- 运行记录可回放（cairn status --replay/--json）
- README 提供可复现脚本与基准数据验证审计与成本上限行为

## 适用场景

- 微调与模型晋升流程中加入成本上限与人工审批
- 对 AI 流水线执行保留篡改证据的审计记录
- 自托管环境下治理团队 ML 工作流

## 场景标签

`模型评测` `微调` `MLOps` · 领域:评测与运维

## 证据(README 行号)

> L5:  Cairn runs your AI and ML pipelines behind budgets, policy, approvals and an audit trail.
> L26: cairn runs the work behind AI as **governed commands**. You declare an
> L37: cairn is **open source** (Apache 2.0) and **self-hosted**: your keys, your

## 星数曲线

```mermaid
xychart-beta
    title "cairndev-sh/cairn 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-01 16 → 2026-12-30 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `184c5ebe022f` · [字段定义](../../DATASET.md)*
