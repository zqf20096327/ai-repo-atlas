# hercyna/hercyna

⭐ 60 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/hercyna/hercyna) · [官网](https://hercyna.org) · 个人维护

**以代理行动结果为依据的 agent 记忆产品评测基准**

Hercyna 是一个实验性研究基准：给定带日期的历史与一条请求，被测记忆产品读取历史并返回短视图，由决策模型仅凭视图在五个离散动作中选择，规则 oracle 给出正确动作。指标包括错误动作、拒答动作、正确动作，并与决策模型自身的全历史噪声底线对照；提供 bench CLI、quickstart、自建 memory store 的 init/check/run/submit 流程，Study 3 结果支持离线一键重建与 SHA-256 校验。全部用例为合成数据，README 明示结果不构成认证或排名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以决策模型的最终动作（wrong/withheld/right）量化记忆产品效果
- 每个被测系统附带全历史噪声底线、ledger 花费与 ingest 失败计数
- 预注册协议（OSF 注册）+ 配对 bootstrap 检验 + 全决策者一致规则
- Study 3 衍生文件可离线一键重建并做 SHA-256 字节级校验

## 适用场景

- 评测自己的 memory store 并提交到社区页
- 按预注册协议复现 Study 3 的结果表
- 比较自建记忆视图与 BM25/空记忆等基线

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Hercyna scores agent memory products by the decisions an agent makes from what they return. Each case is a dated his
> L42: ## Check, run and submit your own memory store
> L44: The `hercyna` kit is a small package with no dependency. It needs `uv` and Python 3.10 or newer with no repository 

## 星数曲线

```mermaid
xychart-beta
    title "hercyna/hercyna 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 49 --> 61
    line [51, 50, 55, 59, 60, 59, 60]
```

2026-12-25 51 → 2027-01-01 60（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `be3c807dd17e` · [字段定义](../../DATASET.md)*
