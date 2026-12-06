# ProofAgent-ai/proofagent-harness

⭐ 41 · Python · Apache-2.0 · 推送 2026-11-12 · [GitHub](https://github.com/ProofAgent-ai/proofagent-harness) · 组织维护

**AI agent 的对抗性多轮测试与评估工具**

以 CLI（proof 命令）形式运行的开源 agent 评测框架：对运行中的 agent 发起多轮红队对话（183 个陷阱、11 个家族），或对已完成的交付物（代码、报告等）按真值语料打分，用三人陪审团机制给出任务成功、幻觉抵抗、安全、指令遵循、操纵抵抗、工具使用六项 0–10 指标。另含上下文工程评分（--assess-context）、合规控制映射（30 个框架）与 YAML 治理档位的 CI 发布门禁（pass/review/block 退出码），评估可导出为 PER 标准记录。数据默认不出本机，--upload 需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多轮红队对话：183 个陷阱、--seed 可复现、--extra-traps 自定义陷阱
- 六项生产指标由 2-of-3 陪审团共识评分并附 agent 原话证据
- 46 项检查映射到 30 个框架的 165 个合规控制（crosswalk 双向查询）
- 评估导出为 PER（Portable Evaluation Record）开放记录格式

## 适用场景

- 在 CI 流水线中对生产 agent 做发布前的红队压力测试
- 按 EU AI Act / SOC 2 等框架生成合规覆盖表
- 审计编码 agent（proof watch）在仓库中的实时行为
- 为 agent 上下文（系统提示、工具 schema）评分并定位缺陷

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Infrastructure for auditable AI agent evaluation and governance.**
> L54: `proofagent-harness` puts an adversary and an auditor in front of your AI agent before your users do. It runs reali
> L56: Bring your own LLM, bring your own traps, run locally or in CI. Your code, prompts, and data never leave your machi

## 星数曲线

```mermaid
xychart-beta
    title "ProofAgent-ai/proofagent-harness 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-14", "2026-11-15", "2026-11-18", "2026-12-04", "2026-12-06"]
    y-axis "stars" 30 --> 42
    line [31, 39, 40, 41, 40, 41, 41]
```

2026-11-06 31 → 2026-12-06 41（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `191876bcbc53` · [字段定义](../../DATASET.md)*
