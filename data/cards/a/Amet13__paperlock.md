# Amet13/paperlock

⭐ 58 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Amet13/paperlock) · [官网](https://amet13.github.io/paperlock/) · 个人维护

**面向 ML 论文作者的 LaTeX 数字与实验结果一致性校验 CLI**

Rust 编写的命令行工具，将 LaTeX 论文中标记的数字（\pl{} 宏）绑定到 JSON/CSV 结果文件的具体字段，用 paperlock.toml 声明来源路径与格式；check 命令逐条比对并输出 stale-number、unverifiable 等规则发现（含文件与行号），fix 可自动改写不一致的数字；figure 通过 SHA-256 哈希记录于 paperlock.lock，防止结果变更后图表过期；支持 SARIF 输出、退出码约定与 W&B/MLflow 导入。明确声明不做任何模型决策，读不到结果时标记 unverifiable。当前为首个可用片段，表格与图片校验在后续计划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- \pl{} 宏 + TOML 绑定将论文数字与 JSON/CSV 结果字段关联，check/fix 校验并自动更正
- 图表以 SHA-256 哈希记录，结果变更后报 stale-figure/unlocked-figure
- 支持 SARIF 2.1.0 输出接入 GitHub code scanning，含分级 fail-on 与退出码约定
- paperlock import 读取 Weights & Biases / MLflow 导出，纯本地不联网

## 适用场景

- 重跑实验后检查论文摘要、正文中的指标数字是否与结果文件一致
- 投稿前确认图表所依据的实验数据未被改动
- 在 CI 中用 GitHub Action 形式对论文仓库做数字一致性门禁

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L15: No model decides anything: it compares the text in your paper with the value in your JSON or
> L83: **Experiment exports**: `paperlock import runs.csv --out results/runs.json` reads a Weights & Biases
> L113: paperlock is one of three tools that cover a paper from experiment to camera-ready: paperlock

## 星数曲线

```mermaid
xychart-beta
    title "Amet13/paperlock 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-21"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-12-13 58 → 2026-12-21 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `2bfdabd8d55d` · [字段定义](../../DATASET.md)*
