# SchlossLab/mikropml-snakemake-workflow

⭐ 13 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/SchlossLab/mikropml-snakemake-workflow) · 组织维护

**用 Snakemake 运行 mikropml 机器学习流程的模板仓库**

该仓库提供一个 Snakemake 工作流模板，用于以可复现、可并行的方式运行 R 包 mikropml 的监督式机器学习流程。Snakefile 中的规则定义输出文件，Snakemake 构建 DAG 调度任务；流程覆盖示例数据预处理、按配置中每个种子与 ML 方法调用 run_ml()、合并结果、绘制 AUROC 性能图并渲染 R Markdown 报告。作者预期用户以 snakedeploy 将其作为模块引入项目或下载仓库后自行修改代码以适配各自任务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按配置文件的种子数与 ML 方法数自动并行调用 run_ml（如 100 种子×4 方法=400 次调用）
- Snakemake DAG 自动解析规则依赖与执行顺序
- 输出交叉验证与测试集 AUROC、超参数性能及基准图，并渲染 markdown 报告
- 支持 snakedeploy 作为模块引入自己的项目

## 适用场景

- 为我的微生物组机器学习任务搭建可复现的并行流程
- 把工作流作为模块集成进我自己的 Snakemake 项目
- 批量跑多组种子与方法并汇总性能报告

## 场景标签

`工作流自动化` `MLOps` · 领域:效率与自动化

## 证据(README 行号)

> L14: mikropml is an R package for supervised machine learning pipelines.
> L27: This workflow preprocesses the example dataset, calls `mikropml::run_ml()`

## 星数曲线

```mermaid
xychart-beta
    title "SchlossLab/mikropml-snakemake-workflow 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-22"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-17 13 → 2026-12-22 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7a724e8c25cc` · [字段定义](../../DATASET.md)*
