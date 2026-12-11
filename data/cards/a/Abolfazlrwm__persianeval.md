# Abolfazlrwm/persianeval

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/Abolfazlrwm/persianeval) · [官网](https://abolfazlrwm.github.io/persianeval/) · 个人维护

**波斯语 LLM 开放基准：13 任务评测与每周排行榜**

面向波斯语（Farsi）的 LLM 评测基准。提供 13 个冻结任务共 2,600 条样本，覆盖阿拉伯/波斯同形字、零宽不连字、口语与书面语、习语及伊朗历史文化知识。附带异步评测 harness（缓存、限速、重试）与 10 个 provider 接入，生成带 bootstrap 置信区间和配对显著性检验的每周排行榜。数据与代码以 Apache-2.0 发布，支持 pip 或 Docker 安装，并提供 Python API 与结果校验命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个任务、2,600 条样本，为波斯语原创而非机器翻译，冻结并带 SHA-256 校验
- 异步评测 harness：缓存、限速、重试，接入 10 个 provider
- 每周排行榜含 bootstrap 置信区间、配对显著性检验与历史归档
- persianeval report 输出按类别错误分析，可生成自包含 HTML 报告

## 适用场景

- 评测模型在波斯语拼写、习语与方言上的表现
- 对比两个模型在波斯语任务上的逐项差异与显著性
- 提交结果进入波斯语 LLM 排行榜

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **An open benchmark for evaluating large language models on Persian (Farsi).**
> L28: - an **async evaluation harness** with caching, rate limiting, retries and ten provider
> L30: - a **weekly leaderboard** with bootstrap confidence intervals, paired significance tests

## 星数曲线

```mermaid
xychart-beta
    title "Abolfazlrwm/persianeval 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-10 7 → 2026-12-11 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `bab55137612e` · [字段定义](../../DATASET.md)*
