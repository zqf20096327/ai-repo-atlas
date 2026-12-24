# sebuzdugan/frai

⭐ 54 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/sebuzdugan/frai) · [官网](https://frai.cc) · 个人维护

**测试 AI agent 是否遵守规则的 CLI：生成可验证签名证据**

FRAI 是一个 Node CLI 工具，用于测试 AI agent 是否遵守声明的规则（如大额退款需人工批准）。它模拟假客户发送借口话术，统计 agent 违规次数，支持 human ON/OFF 对照运行，并输出包含全部尝试记录的签名证据文件，买方可离线复核。目前支持两类测试：人工审批承诺与工具调用日志完整性，可通过 HTTP 地址接入自有 agent，结果分 Holds/Fails/Too close to call 三档。限制：测试在副本与模拟环境进行，结果为时点性检查而非认证或审计。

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

- 模拟客户对 agent 进行 50 次规则违规统计
- human ON/OFF 对照验证测试可区分性
- 输出签名证据文件，买方可用 npx frai verify 复核
- 支持接入自有 agent 或使用内置示例 agent

## 适用场景

- 向买方证明我的退款 agent 每次都等待人工批准
- 在 CI 中对 agent 的规则遵守情况做回归测试
- 检查产品是否向用户声明了 AI 使用

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: **FRAI plays the customer.** It sends your AI agent fake customers with the classic excuses, and counts how often i
> L70: **1. Connect it.** This is the real work: four small HTTP addresses, on a test copy with fake data. Start from the 
> L83: npx frai test approvals

## 星数曲线

```mermaid
xychart-beta
    title "sebuzdugan/frai 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 53 --> 55
    line [54, 54]
```

2026-11-25 54 → 2026-12-24 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f3eb374efdfc` · [字段定义](../../DATASET.md)*
