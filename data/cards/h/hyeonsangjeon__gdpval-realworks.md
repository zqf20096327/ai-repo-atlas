# hyeonsangjeon/gdpval-realworks

⭐ 30 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/hyeonsangjeon/gdpval-realworks) · [官网](https://hyeonsangjeon.github.io/gdpval-realworks/) · 个人维护

**评测 LLM 完成真实职业任务的基准流水线与证据面板**

面向 GDPVal Gold Subset 的可复现评测工程：220 个来自 9 个行业、44 种职业的真实专业任务（电子表格、报告、演示文稿等文件交付物），以 YAML 定义实验、GitHub Actions 执行、Docker 沙箱隔离生成代码、Parquet 保存结果，并用 React 静态面板展示排行榜、行业热力图、外部评分与成本记录。区分执行完成、工件完整性、Self-QA 与外部评分四种信号；本地面板路径无需云凭据与模型调用，云批量运行需 Azure OIDC 与 Hugging Face 写 token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 220 任务 / 9 行业 / 44 职业的 GDPVal Gold Subset 评测
- configure→execute→preserve evidence→grade→compare 的可复现流水线
- Docker 沙箱执行（禁网、资源限制）与四种执行模式
- 静态 React 证据面板：排行榜、热力图、任务明细与评分分析

## 适用场景

- 我想在真实职业任务上批量评测 LLM 并留存可审计证据
- 团队需要按行业对比模型的完成率、延迟与外部评分
- 复现他人的评测实验并检查工件与成本记录

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6:  A reproducible experiment pipeline and evidence dashboard for the GDPVal Gold Subset: 220 tasks across 9 sectors an
> L91: **configure -> execute -> preserve evidence -> grade -> compare**. A YAML file
> L125: Steps 0-7 own experiment execution and publication. External grading is a

## 星数曲线

```mermaid
xychart-beta
    title "hyeonsangjeon/gdpval-realworks 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-16", "2026-12-28"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-29 29 → 2026-12-28 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `e19b7753b6a6` · [字段定义](../../DATASET.md)*
