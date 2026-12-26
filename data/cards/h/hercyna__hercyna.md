# hercyna/hercyna

⭐ 50 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/hercyna/hercyna) · [官网](https://hercyna.org) · 个人维护

**以代理后续动作计分的 agent 记忆产品基准**

Hercyna 是一个实验性研究基准，用于对 agent 记忆产品评分：每条用例由带日期的历史与一个请求组成，被测记忆产品读取历史并返回简短视图，decider 模型只读该视图并从五个离散动作中选一，规则 oracle 给出正确动作。指标包括 wrong action、withheld action、right action、decider 自身全历史噪声底线、开销与摄取失败数，行序不排名。提供 bench CLI：init/check/run/submit 支持用户自测并提交自己的记忆存储，Study 3 结果可通过脚本离线重建并以 SHA-256 校验。所有用例为合成数据，README 明确声明结果非认证或背书。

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

- 以代理读完记忆视图后的实际动作计分（wrong/withheld/right 并列呈现）
- 预注册协议（OSF 注册与 OpenTimestamps 时间戳）与配对 bootstrap 统计规则
- bench CLI 支持 init/check/run/submit 自测记忆存储并提交社区页
- Study 3 派生文件可离线重建并按 SHA-256 字节校验

## 适用场景

- 为自己的 agent 记忆存储跑一次基准并提交社区结果
- 在协议固定的合成用例上对比记忆产品与 BM25/空记忆等基线
- 离线复现并核验 Study 3 的论文数值与数据包

## 场景标签

`Agent 记忆` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5: Hercyna scores agent memory products by the decisions an agent makes from what they return. Each case is a dated his
> L7: Every metric is shown side by side: **wrong action**, **withheld action** and **right action**, paired with the deci
> L24: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "hercyna/hercyna 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 49 --> 52
    line [51, 50]
```

2026-12-25 51 → 2026-12-26 50（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `c493cca0ac0d` · [字段定义](../../DATASET.md)*
