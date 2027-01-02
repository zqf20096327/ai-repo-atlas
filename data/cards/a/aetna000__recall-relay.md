# aetna000/recall-relay

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/aetna000/recall-relay) · [官网](https://huggingface.co/datasets/atmem/recall-relay-leaderboard) · 组织维护

**AI 记忆系统开放排行榜：统一 50 题测准确性、速度与成本**

针对 AI 记忆系统的公开排行榜：在相同的 50 道 LongMemEval-S 问题上，让各记忆系统保存并检索约 48 段对话历史，统一由 Gemini 模型读取检索结果作答，答案匿名盲评后发布。衡量三个维度：答对数、保存/检索耗时、AI 调用成本。任何人可按固定协议提交自己的系统，仓库提供 leaderboard.py 提交工具、各系统运行脚本与完整规则文档。维护方为榜单上 AtMem 的团队，通过盲评与公开复核机制处理利益关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 50 题、统一读答模型、匿名盲评的评测协议
- 同时报告准确率、保存/检索速度与 AI 成本三项指标
- 提供 leaderboard.py 提交工具与各记忆系统的运行脚本
- 数据发布在 Hugging Face，问题经 SHA-256 校验

## 适用场景

- 为我的记忆系统提交统一基准测试并上榜
- 对比 Mem0、Supermemory 等系统在同一任务上的表现
- 复现某系统的评测运行或复核评分结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **The open leaderboard for AI memory systems**
> L22: ## Leaderboard
> L57: ## The standard

## 星数曲线

```mermaid
xychart-beta
    title "aetna000/recall-relay 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `86131d445574` · [字段定义](../../DATASET.md)*
