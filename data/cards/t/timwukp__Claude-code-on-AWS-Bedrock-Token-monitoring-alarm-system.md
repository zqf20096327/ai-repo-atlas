# timwukp/Claude-code-on-AWS-Bedrock-Token-monitoring-alarm-system

⭐ 13 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/timwukp/Claude-code-on-AWS-Bedrock-Token-monitoring-alarm-system) · [官网](https://github.com/timwukp/Claude-code-on-AWS-Bedrock-Token-monitoring-alarm-system) · 个人维护

**面向企业的 AWS Bedrock token 用量监控与成本治理平台**

部署到 AWS 账户的多租户平台，测量 Bedrock token 用量并按四级优先级阶梯（应用推理配置文件标签、requestMetadata、身份提示、untagged）将成本归属到项目，叠加 AWS Cost Anomaly Detection 的 ML 异常检测、预算硬停、DORA 交付指标与 AI 编码 ROI 估算。由 CDK 定义的 10 个可独立部署栈组成，含 React 仪表盘与 23 个 REST 端点；强制类控制默认关闭，历史数据需一次性离线归属处理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四级成本归属阶梯：标签化应用推理配置文件（IAM 可强制）优先
- ML 基线异常检测（AWS Cost Anomaly Detection）替代静态阈值
- DORA 指标按 All/AI-assisted/Human-only PR 拆分，与成本联动计算 $/deployment
- 按费率区分定价 cache 读（0.1×）与写（1.25×/2×），月度对账单据

## 适用场景

- 回答 Bedrock 账单由哪个团队/项目产生
- 在支出达到阈值时自动施加成本硬停（可选开启）
- 评估 AI 编码助手的投入是否匹配交付产出

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L4:  A cross-industry, multi-tenant platform for monitoring token usage, detecting cost anomalies,
> L74: **Scope of what the platform adds.** It does not change Bedrock's pricing or behavior. Its
> L108: - **Data plane** — Bedrock Model Invocation Logging -> S3 (KMS) -> Glue + Athena workgroup

## 星数曲线

```mermaid
xychart-beta
    title "timwukp/Claude-code-on-AWS-Bedrock-Token-monitoring-alarm-system 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-30 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `31f8f4e8444c` · [字段定义](../../DATASET.md)*
