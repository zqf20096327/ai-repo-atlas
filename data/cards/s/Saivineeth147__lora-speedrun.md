# Saivineeth147/lora-speedrun

⭐ 153 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Saivineeth147/lora-speedrun) · 个人维护

**LoRA 微调速度竞技场：固定任务与硬件的公开计时排行榜**

以 modded-nanogpt 形式组织的 LoRA 微调竞速项目：设置两条冻结赛道（GSM8K/Qwen2.5-1.5B、SQuAD/SmolLM2-1.7B），统一在单张 L40S 上以 wall-clock 排名，目标分数与可训练参数上限（≤30M adapter 参数）均固定。每条纪录须在断网的 Modal 沙箱中用新种子独立重跑 3 次通过才算数，提交经 CI 校验与自动化安全审查后由维护者触发验证。官方计时在 Modal 沙箱进行，其免费额度覆盖完整运行；本地 24GB+ GPU 可选用于非正式迭代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两条冻结赛道：不同模型家族与任务类型，检验技术迁移性
- 纪录须 3× 新种子重跑验证，含 adapter 审计与模型/数据哈希校验
- 提交经 CI 静态校验与自动化安全审查，结果公开公示
- 机器可读赛道规格 spec.yaml/spec-t2.yaml 与完整规则 TASK.md

## 适用场景

- 验证某个 LoRA 微调提速技巧在统一基准下是否真实有效
- 在 Modal 免费额度内参与微调竞速并提交纪录
- 查阅纪录报告中的机制说明与被否决变体作实验参考

## 场景标签

`模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L10: frozen task, frozen hardware, and a public leaderboard of wall-clock records. Every record is
> L56: |**Metric**|**Training wall-clock. Lower wins.**|same|

## 星数曲线

```mermaid
xychart-beta
    title "Saivineeth147/lora-speedrun 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-30"]
    y-axis "stars" 150 --> 154
    line [151, 152, 153, 152, 153, 153]
```

2026-12-01 151 → 2026-12-30 153（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `94d1f7f47017` · [字段定义](../../DATASET.md)*
