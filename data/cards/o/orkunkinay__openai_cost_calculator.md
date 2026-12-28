# orkunkinay/openai_cost_calculator

⭐ 16 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/orkunkinay/openai_cost_calculator) · [官网](https://orkunkinay.github.io/openai_cost_calculator/) · 个人维护

**为 LLM API 调用计算精确美元成本的 Python 库**

面向调用 LLM API 的开发者，对 13 个计费提供商的 API 用量进行可审计的美元成本计算。价格目录随包分发，计算不做网络调用、结果确定、可离线运行；提供商特有的计费细节（缓存读写 TTL、长上下文阶梯、batch/flex/priority 服务档、区域端点、分时段定价、多模态 token、模型 ID 格式）由库内部解析。价格通过每周 GitHub Actions 任务从官方定价源同步校验；每个 Cost 记录 source_url 与 verified_at，未验证价格不做静默回退。另提供 CLI 与遵循 Agent Skills 标准的 occ skill。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 13 个计费提供商，价格自动取自官方定价 API 或文档
- 价格目录内置于包中，无网络调用，结果确定且可离线运行
- 支持缓存读写、长上下文阶梯、服务档、区域、时段等计费条件
- 每个 Cost 携带 source_url 与 verified_at，未验证费率不回退

## 适用场景

- 为应用中每次 LLM API 调用记录精确成本
- 比较同一请求在不同计费提供商下的费用
- 给编码 agent 设置预算并在达到阈值时告警
- 审计企业账户下与目录价不同的协商费率

## 场景标签

 · 领域:LLM 基础设施/成本核算

## 证据(README 行号)

> L6: **Exact, auditable USD cost calculation for LLM API usage across 13 billing providers** —
> L20: Application code names a provider and a model. Everything provider-specific — model id
> L22: long-context thresholds, peak hours, scheduled price changes — is resolved by the library.

## 星数曲线

```mermaid
xychart-beta
    title "orkunkinay/openai_cost_calculator 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-29 16 → 2026-12-28 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9d8840fb835e` · [字段定义](../../DATASET.md)*
