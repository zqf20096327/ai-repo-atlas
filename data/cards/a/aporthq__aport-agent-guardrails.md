# aporthq/aport-agent-guardrails

⭐ 29 · Shell · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/aporthq/aport-agent-guardrails) · [官网](https://aport.io/frameworks) · 组织维护

**AI agent 工具调用前的确定性授权护栏层**

在 agent 工具执行前校验每次调用是否持有有效 passport 并符合策略上限，输出 allow/deny 决定并记录审计日志；默认 fail-closed，验证失败即阻止高风险动作。提供 npx CLI 向导为 GitHub 仓库与多个 agent 框架安装运行时钩子，也可经 Python/TypeScript 库（OAPGuardrailProvider）在应用内逐调用校验。passport 支持托管或本地 JSON 两种形式，决策格式基于 Open Agent Passport v1.0 标准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工具执行前的确定性策略校验（runtime hook，非提示词指令）
- 托管 passport 云端验证 p50 约 53ms（N=1,000）
- 支持 warn/observe 分级上线模式与本地离线 passport
- adversarial 测试bed 数据：879 次顶级限制性尝试 0 成功

## 适用场景

- 为 AI 辅助修改的 GitHub 仓库设置合并前策略护栏
- 给 Claude Code/Cursor 等 agent 工具调用加执行前授权
- 企业 IT 团队统一部署 agent 设备策略

## 场景标签

 · 领域:AI Agent 安全治理

## 证据(README 行号)

> L21: Deterministic pre-action authorization for AI agents. Guardrails run before supported tool execution, so prompt inj
> L142: **Two ways to use APort:** (1) **Guardrails (CLI/setup)** — run the installer to create your passport and config; 

## 星数曲线

```mermaid
xychart-beta
    title "aporthq/aport-agent-guardrails 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-15", "2026-12-26"]
    y-axis "stars" 28 --> 31
    line [30, 29, 29]
```

2026-11-27 30 → 2026-12-26 29（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d8166170f860` · [字段定义](../../DATASET.md)*
