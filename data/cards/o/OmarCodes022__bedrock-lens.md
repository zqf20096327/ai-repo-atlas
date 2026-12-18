# OmarCodes022/bedrock-lens

⭐ 50 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/OmarCodes022/bedrock-lens) · 个人维护

**AWS Bedrock 用量与成本实时监控 CLI**

面向运行 AWS Bedrock 的团队，补足 Cost Explorer 24–48 小时延迟造成的监控空白：读取 CloudWatch 模型调用日志，按各模型定价计算 token 用量与费用并渲染表格。首次运行 --setup 向导自动创建日志组、IAM 角色并开启调用日志；支持 --live 每 5 秒轮询并按事件 ID 去重；定价从 AWS 价格 CSV 与 Price List API 拉取并缓存 24 小时，未收录模型可手动录入一次性价格覆盖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 CloudWatch 调用日志，按模型定价实时计算 token 用量与成本
- --setup 向导一键创建日志组/IAM 角色并开启模型调用日志
- --live 模式 5 秒轮询、90 秒重叠窗口、按事件 ID 去重
- 定价双源拉取并缓存 24 小时，未收录模型支持手动价格覆盖

## 适用场景

- 实时查看今天/昨天/本周的 Bedrock 模型调用量与花费
- 按 AWS profile 和 region 分别统计不同环境的用量
- 为 FinOps 成本核算导出按模型细分的 token 与费用数据

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Real-time token usage and cost monitoring for AWS Bedrock, because Cost Explorer won't tell you until tomorrow.
> L9: When running Bedrock agents, you're flying blind. AWS Cost Explorer has a 24–48 hour lag. CloudWatch has live data, 
> L62: Bedrock writes a JSON record to `/aws/bedrock/model-invocations` in CloudWatch for every model call. Each record co

## 星数曲线

```mermaid
xychart-beta
    title "OmarCodes022/bedrock-lens 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-18"]
    y-axis "stars" 49 --> 51
    line [50, 50]
```

2026-12-14 50 → 2026-12-18 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `1ea2a5450771` · [字段定义](../../DATASET.md)*
