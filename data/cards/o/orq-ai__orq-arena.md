# orq-ai/orq-arena

⭐ 25 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/orq-ai/orq-arena) · [官网](https://orq-ai.github.io/orq-arena/) · 组织维护

**在自有提示词上对多个 LLM 做对战评测并输出 ELO 排名**

基于 Python 的 LLM 竞技场基准工具：对自己的模型池运行循环赛，由评审团对每对答案做盲评（默认双向换序以防位置偏差），用 Bradley-Terry 模型拟合出带 95% 置信区间的 ELO 排名，输出自包含 HTML 报告与逐轮投票明细。模型调用经由 orq.ai 路由网关（单一 API key），费用在运行前预估并确认；支持换评审重判、人工抽查标注和 --tui 实时观看。依赖 Python>=3.10 与 uv，经 uv tool install 部署。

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

- 循环赛+盲评评审团，双向换序投票并丢弃顺序敏感的投票
- Bradley-Terry ELO 排名，带 bootstrapped 95% 置信区间与 Too close to call 判定
- 逐轮数据落盘 battles.jsonl，报告可在无模型调用下本地再生
- 支持换评审团重判与人工评分对照（annotate/anchor）

## 适用场景

- 用自己的提示词为产品选默认模型
- 新模型发布后一条命令重排模型池
- 生成成对偏好数据供后续分析
- 评估 thinking 模式在自己工作负载上是否有收益

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L27: Models are called through the orq.ai router gateway, so one API key covers every provider; judging is evaluatorq, o
> L13: One command runs a round-robin tournament over your models. A panel of judges compares every pair of answers blind,

## 星数曲线

```mermaid
xychart-beta
    title "orq-ai/orq-arena 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-26 25 → 2026-12-25 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `45cc5c5d3452` · [字段定义](../../DATASET.md)*
