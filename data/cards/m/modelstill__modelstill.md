# modelstill/modelstill

⭐ 7 · TypeScript · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/modelstill/modelstill) · [官网](https://docs.modelstill.com) · 个人维护

**LLM 变更的 CI 发布门禁：用黄金数据集回归测试每次改动**

面向将 LLM 功能交付上线的团队的 CI 评测框架：将每次 prompt 与模型变更对版本化黄金数据集回归测试，用精确校验或经人工标注验证的 LLM 裁判（一致率、Cohen's kappa、偏差校正）打分，并与已接受基线做逐例配对比较，输出含置信区间、翻转率、成本与 p95 延迟的通过/失败判定。提供 GitHub Action 在 PR 上发布结论、pytest 插件与 MCP server。Python 包尚未发布到 PyPI，需从仓库安装。Apache-2.0，自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 配对基线比较与置信区间下界的发布门禁判定（exit 0/2）
- LLM 裁判经人工标签验证（一致率、kappa、假通过/假失败），拒绝同族裁判
- 门禁同时检查质量、翻转率、成本与 p95 延迟
- GitHub Action 复合 action 在 PR 评论发布结论，无需 provider key

## 适用场景

- 每次改 prompt 或换模型前在 CI 里跑回归评测再决定能否发布
- 把已记录的线上调用日志转成带版本的黄金数据集
- 用经人工验证的 LLM 裁判给开放性任务打分
- 换模型前重放已录调用，比较新旧模型一致率

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **An open-source LLM evaluation framework for CI.** Regression-test every prompt and model change against
> L24: |Run regression checks on every prompt and model update|`modelstill report gate` compares the candidate with the ac
> L95: - **Eval tools** such as promptfoo, DeepEval and Inspect score outputs. ModelStill records their

## 星数曲线

```mermaid
xychart-beta
    title "modelstill/modelstill 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-22", "2026-12-25"]
    y-axis "stars" 2 --> 8
    line [3, 6, 7, 7]
```

2026-11-30 3 → 2026-12-25 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `7306ce34c025` · [字段定义](../../DATASET.md)*
