# ajaybe-ops/wandb-ray-sweep

⭐ 3 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ajaybe-ops/wandb-ray-sweep) · 个人维护

**为 ML 开发者提供可复现的 Ray Tune+Optuna+ASHA 超参搜索模板**

一个超参数扫描工程模板：Ray Tune 执行试验，Optuna TPE 负责贝叶斯采样（method: bayes），ASHA 调度器提前终止弱试验，Weights & Biases 作为记录系统。作者自实现 WandbRunLogger（每个 trial 一个 W&B run），拒绝 Ray 自带的 WandbLoggerCallback。可复现性通过按配置哈希的 per-trial 种子、固定数据种子、线程钉扎与赢家重放断言（repro-tol）实现。任务为 CPU-only 的确定性回归，可在笔记本与 CI 运行；支持离线 W&B 模式（无需 API key，wandb sync 后补上传）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ray Tune + Optuna TPE + ASHA 的超参扫描流水线
- 自定义驱动侧 WandbRunLogger：每 trial 一个同步 W&B run，记录 asha_stop/failure 事件
- 结构化可复现：config 哈希种子、线程钉扎、赢家重放断言（默认容差 1e-6）
- 离线模式为一等公民：无 API key 写 .wandb 文件，wandb sync 后补上传

## 适用场景

- 为 PyTorch 项目搭建可复现的超参数搜索
- 在 CI 中运行超参扫描并保留证据
- 需要每个 trial 失败状态如实写入 W&B 的场景

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L10: **Ray Tune** executes trials, **Optuna TPE** proposes them (`method: bayes`),
> L24: Ray Tune is the execution engine: it owns trial scheduling, checkpoint
> L27: `config/sweep.yaml` is the single source of truth for the space and objective.

## 星数曲线

```mermaid
xychart-beta
    title "ajaybe-ops/wandb-ray-sweep 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e596a86a5518` · [字段定义](../../DATASET.md)*
