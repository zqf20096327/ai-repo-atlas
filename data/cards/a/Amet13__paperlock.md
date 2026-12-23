# Amet13/paperlock

⭐ 58 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Amet13/paperlock) · [官网](https://amet13.github.io/paperlock/) · 个人维护

**给研究者核正 LaTeX 论文数字与实验结果一致的 CLI 工具**

Rust 编写的命令行工具，把论文 .tex 中用 \pl 标记的数字绑定到 JSON/CSV 结果文件的指定路径，check 时逐条比对并报告 stale-number、unverifiable 等规则命中，fix 可自动改写。支持 check 跟踪 \input/\include 等引用、均值±标准差种子统计、图表 SHA-256 锁定与版本间数字 diff、W&B/MLflow 导入、SARIF 输出与 GitHub Action。源文件限制在项目文件夹内且不访问网络。属于 paperlock → overfull → proofback 流水线的一环。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- \pl 标记 + TOML 绑定，将论文数字与 JSON/CSV 结果逐项比对并可自动修正
- 图表锁定：对 figures 记录 SHA-256，结果变化时报告 stale-figure
- 导入 Weights & Biases / MLflow 导出，支持 mean±std 多种子统计
- 输出 SARIF 2.1.0 供 GitHub code scanning，提供 GitHub Action

## 适用场景

- 重跑实验后批量核对并更新论文中所有实验数字
- 投稿前确保图表由最终结果文件重新生成
- rebuttal 阶段用 diff 对比新旧版本数字变动
- 在 CI 中自动检查论文数字一致性

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L15: No model decides anything: it compares the text in your paper with the value in your JSON or
> L12: 91.2. paperlock finds every number in your `.tex` that no longer matches your results files,

## 星数曲线

```mermaid
xychart-beta
    title "Amet13/paperlock 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-23"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-12-13 58 → 2026-12-23 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `e25b2edcdd88` · [字段定义](../../DATASET.md)*
