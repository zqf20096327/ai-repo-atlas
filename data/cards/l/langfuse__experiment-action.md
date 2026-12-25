# langfuse/experiment-action

⭐ 18 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/langfuse/experiment-action) · 组织维护

**在 CI 流水线中运行 Langfuse 实验的 GitHub Action**

Langfuse 官方提供的 GitHub Action，把 LLM 实验脚本接入 CI 流水线：加载用户实验脚本并对 Langfuse 数据集运行，将结果以评论形式回帖到 PR，检测到回归（RegressionError）时可让任务失败。支持 Python 与 TypeScript/JavaScript 混合实验目录，自动按需安装对应 SDK（可跳过自行管理），输出 result_json 与 failed 状态，并注入 git SHA、分支、PR URL 等 CI 元数据。需要 Langfuse API key；fork PR 上评论功能受 GitHub 权限限制不可用。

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

- 实验结果自动回帖 PR，回归时可使 CI 失败
- 同一目录混跑 .py 与 .ts/.js 实验脚本，逐脚本检测运行时
- 自动注入 git SHA、分支、PR URL、job URL 等 Langfuse 元数据
- 支持并行 matrix，多任务共享一条带分节的 PR 评论

## 适用场景

- 在 PR 流程中跑 LLM 数据集评测并拦截准确率回归
- 让实验结果与评分历史沉淀到 Langfuse 平台
- 按模型/参数并行 matrix 跑同一实验并汇总对比结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: Run a Langfuse experiment in your CI pipeline. The
> L14: is detected. Learn more in the Langfuse docs on
> L63: Your experiment script must define a function named `experiment`. The action

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/experiment-action 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-22", "2026-12-25"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-26 17 → 2026-12-25 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `8c0ab5ceb17c` · [字段定义](../../DATASET.md)*
