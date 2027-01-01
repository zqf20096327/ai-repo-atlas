# sebuzdugan/frai

⭐ 54 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/sebuzdugan/frai) · [官网](https://frai.cc) · 个人维护

**为 AI agent 承诺做自动化测试并签名结果的 CLI 工具**

FRAI 通过伪造客户对 agent 运行 100 次测试，记录其全部工具调用，用普通代码（无 AI 评审）统计违规次数，验证 agent 是否遵守承诺（如大额退款需人工审批）。结果签名为单个文件，可离线用 npx frai verify 复核；支持 --ci 模式使构建在承诺不成立时停止。面向 agent 开发者，通过 npm 分发，需 Node 18+，MIT 许可；当前仅支持测试退款类两种承诺，另提供付费的官方运行签名服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100 次对照运行（审批步骤开/关各 50 次）验证 agent 承诺
- 代理记录每次工具调用，纯代码计数无 AI 评审
- 结果为单个签名文件，支持离线 npx frai verify 复核
- --ci 模式集成到构建流程

## 适用场景

- 测试退款 agent 是否在无人审批时支付大额退款
- 在 CI 中阻断承诺不成立的 agent 构建
- 生成可供买方离线复核的签名测试结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6:  FRAI runs your agent 100 times with fake customers and counts every broken promise.
> L66: - **Reads what the agent did,** not what it says it did. FRAI records every tool call sent through its proxy.
> L73: It tests two promises today, both for agents that handle refunds: a human approves the big ones, and every tool cal

## 星数曲线

```mermaid
xychart-beta
    title "sebuzdugan/frai 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 53 --> 55
    line [54, 54]
```

2026-12-03 54 → 2027-01-01 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `65a5e5ce2f51` · [字段定义](../../DATASET.md)*
