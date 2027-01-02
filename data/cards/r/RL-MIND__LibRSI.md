# RL-MIND/LibRSI

⭐ 55 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/RL-MIND/LibRSI) · 组织维护 · 中文 README

**给 RSI 研究者提供的递归自我改进方法统一评测框架**

LibRSI 在同一评测协议下比较 agent 递归自我改进（RSI）方法：固定驱动模型、任务切分与接受规则，按数据、超参数、harness 三类更新统一每轮预算。方法经提名、验证对比、共享执行服务接入运行日志，Test 结果不参与搜索选择。附八种方法在 BFCL/ALFWorld/WebShop 上两个模型、96 次运行共 576 轮的比较结果。面向 RSI 研究者、agent 开发者与评测团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一协议下比较数据/超参数/harness 三类 RSI 更新
- 验证控制器仅在接受修复多于引入失败时替换父代 agent
- 收录 Re-ReST、LLAMBO、GEPA、ACE 等 7 种已发表方法
- 提供 96 次运行、576 轮的比较结果与运行日志追溯

## 适用场景

- 在同一评测规则下对比自己的 RSI 方法与已发表方法
- 作为 agent 开发者测试新算子与现有方法并排效果
- 追溯运行日志区分被拒绝的提案与无提案轮次

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4: LibRSI — A unified framework for agent-level recursive self-improvement
> L17: For each model and benchmark, LibRSI starts methods from the same base model, uses the same task splits and applies
> L88: - **RSI researchers** can compare model and harness updates under the same evaluation rule.

## 星数曲线

```mermaid
xychart-beta
    title "RL-MIND/LibRSI 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 31 --> 58
    line [33, 54, 56, 56]
```

2026-12-30 33 → 2027-01-02 56（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `23030999a869` · [字段定义](../../DATASET.md)*
