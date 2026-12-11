# justi/ruby_llm-contract

⭐ 36 · Ruby · MIT · 推送 2026-11-17 · [GitHub](https://github.com/justi/ruby_llm-contract) · 个人维护

**为 ruby_llm 加输出校验、模型升级重试与 CI 回归评估的 Ruby gem**

包装 RubyLLM::Chat 的运行时契约层：按 JSON schema 与业务规则校验模型返回，校验失败时按 retry_policy 逐级升级到更强模型；提供预检成本上限、逐次调用的 token/成本追踪（含缓存 token），以及将同一 Step 用作回归评估单元、在 CI 中以基线数据集拦截 prompt/模型变更。以 Ruby gem 形式分发，依赖 ruby_llm 2.1.1+（2.x）与 Ruby ≥ 3.2，示例面向 Rails 应用，默认目录 app/contracts/。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- schema + 业务规则校验失败时按重试链升级模型而非直接返回失败
- max_cost 预检拒绝与逐调用成本追踪（含 prompt-cache token，无法定价时标记 unknown）
- 同一 Step 复用为回归评估，基线比对后以红 CI 阻断合并
- 提供 RSpec/Minitest stub 助手与多步 pipeline 组合

## 适用场景

- Rails 应用中 LLM 输出直接渲染进 UI，需保证 schema 严格可渲染
- 用低成本模型跑生产，校验失败时自动升级到更强模型
- 修改 prompt 或换模型前在 CI 中跑回归评估防质量漂移
- 按调用追踪 LLM 成本并对超预算请求预检拒绝

## 场景标签

`模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: Your eval passed. Prod broke anyway? This gem wraps `RubyLLM::Chat` with input/output contracts, business-rule valid
> L7: `ruby_llm` handles the HTTP side (rate limits, timeouts, streaming, tool calls, embeddings). This gem handles what t

## 星数曲线

```mermaid
xychart-beta
    title "justi/ruby_llm-contract 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-04", "2026-12-11"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-12 35 → 2026-12-11 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `88224f90810b` · [字段定义](../../DATASET.md)*
