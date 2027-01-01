# sebuzdugan/frai

⭐ 54 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/sebuzdugan/frai) · [官网](https://frai.cc) · 个人维护

**AI agent 行为承诺的本地测试工具：跑 100 次并签署证据**

FRAI 是一个 npm CLI 工具，用模拟客户对 AI agent 做行为测试：通过代理记录 agent 的每次工具调用，统计承诺规则（如大额退款需人工批准）在 100 次运行中的遵守情况，其中 50 次为关闭规则的对照组。无 AI 评判者，由普通代码计数；测试结束生成单个签名证据文件，可离线用 npx frai verify 复核；支持 --ci 模式在 CI 中阻断构建。当前仅测试两种退款类承诺，本地运行，需要 Node 18+。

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

- 代理记录全部工具调用，按行为而非声明计数
- 无 AI 评判，普通代码统计；含 50 次对照自检
- 生成单个签名证据文件，支持离线复核
- 支持 CI 集成（--ci 模式阻断构建）

## 适用场景

- 上线前测试退款类 agent 是否真的执行人工审批
- 在 CI 流水线中阻断违反承诺的构建
- 生成可离线复核的签名测试证据交付买方

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6:  FRAI runs your agent 100 times with fake customers and counts every broken promise.
> L67: - **No AI judge.** Plain code counts.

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `457bfcd03e1e` · [字段定义](../../DATASET.md)*
