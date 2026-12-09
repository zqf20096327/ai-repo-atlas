# mupt-ai/self-bench

⭐ 35 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/mupt-ai/self-bench) · [官网](https://selfbench.dev) · 组织维护

**从仓库已合并 PR 生成私有评测，测编码 agent 与模型**

SelfBench 从仓库已合并的 PR 重建任务：PR 描述转为指令，由编写 agent 生成隐藏测试与参考解，任务需通过失败/通过/重跑与独立审查四道校验后成为 Harbor 原生任务。用户通过 Web 应用（app.selfbench.dev）连接仓库、批量生成数据集、选择模型与 harness 在沙箱中运行，并以准确率-成本图表与 Pareto 前沿展示结果；全部操作可用 CLI 或 API 完成，模型与沙箱使用组织自己的 API key。生产部署参考 GCP 架构，也可用 Docker Compose 本地运行完整栈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从已合并 PR 自动生成含隐藏测试与参考解的 Harbor 任务
- 四道任务校验：无解失败、原解通过、重跑通过、独立审查
- 准确率 vs 成本排行与 Pareto 前沿可视化，可发布公开榜单
- CLI/API 与 Web 应用三通道操作，key 由用户自管

## 适用场景

- 在自己仓库的 PR 上私有评测编码 agent 表现
- 按准确率与成本对比选择适合本仓库的模型与 harness
- 为开源仓库发布公开的模型评测榜单

## 场景标签

`模型评测` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: Public benchmarks tell you how a model does on someone else's code. SelfBench tells you how it does on yours: it tu
> L35: For each merged PR, SelfBench rebuilds the task from the commit before the change: the PR's own request becomes the
> L44: 4. **Run**: pick models, harnesses, and a sandbox, and run them on the approved tasks.

## 星数曲线

```mermaid
xychart-beta
    title "mupt-ai/self-bench 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-12-04", "2026-12-09"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-10 34 → 2026-12-09 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `294c9bdeac94` · [字段定义](../../DATASET.md)*
