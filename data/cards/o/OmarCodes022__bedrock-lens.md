# OmarCodes022/bedrock-lens

⭐ 50 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/OmarCodes022/bedrock-lens) · 个人维护

**AWS Bedrock 的实时 token 用量与成本监控 CLI**

读取 CloudWatch 中 Bedrock 模型调用日志（模型 ID、输入/输出 token 数），按各模型定价计算成本并渲染表格，弥补 Cost Explorer 24–48 小时延迟的问题。提供一次性 setup 向导创建日志组与 IAM 角色并开启调用日志；--live 模式每 5 秒轮询并按事件 ID 去重；价格从两个 AWS 数据源启动时拉取并按区域缓存 24 小时，未收录模型可手动录入覆盖价。依赖 Python 3.10+ 与具备相应 CloudWatch/Bedrock/pricing 权限的 AWS 凭证。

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

- 实时读取 CloudWatch 调用日志并按模型定价计算成本
- --live 模式每 5 秒轮询、按事件 ID 去重
- 价格双源缓存 24 小时，未收录模型支持手动覆盖价
- --setup 向导一键创建日志组、IAM 角色并启用调用日志

## 适用场景

- 运行 Bedrock agent 时实时掌握 token 消耗与成本
- 按区域查询当天/昨天/本周的模型用量
- 为 FinOps 团队提供跨多 profile 的用量报表
- 设置用量阈值超限时的退出码与通知

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Real-time token usage and cost monitoring for AWS Bedrock, because Cost Explorer won't tell you until tomorrow.
> L9: When running Bedrock agents, you're flying blind. AWS Cost Explorer has a 24–48 hour lag. CloudWatch has live data, 
> L66: Bedrock writes a JSON record to `/aws/bedrock/model-invocations` in CloudWatch for every model call. Each record co

## 星数曲线

```mermaid
xychart-beta
    title "OmarCodes022/bedrock-lens 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-22"]
    y-axis "stars" 49 --> 51
    line [50, 50]
```

2026-12-14 50 → 2026-12-22 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `939058f84c60` · [字段定义](../../DATASET.md)*
