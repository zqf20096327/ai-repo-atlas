# Amet13/paperlock

⭐ 58 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Amet13/paperlock) · [官网](https://amet13.github.io/paperlock/) · 个人维护

**让 LaTeX 论文数字与实验结果文件保持一致的 CLI 校验工具**

面向写学术论文的研究者：用 \pl 宏标记论文中来自实验的数字，在 paperlock.toml 中将键绑定到 JSON/CSV 结果文件路径，check 命令比对论文文本与结果值并报告 stale-number 等规则项，fix 可自动更新。支持图件经 SHA-256 锁定、W&B/MLflow 导入、SARIF 输出与 GitHub Action。README 声明处于 first working slice 阶段，暂不支持表格与图件的部分功能；源文件须在项目目录内且不超过 64 MB。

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

- check/fix 比对论文数字与 JSON/CSV 结果文件并给出 file:line 定位
- 图件用 SHA-256 记录到 paperlock.lock，检测结果过期
- 支持 Weights & Biases 与 MLflow 导出导入（本地，不联网）
- 输出 SARIF 2.1.0 与 finding-v1 JSON，可接入 GitHub code scanning

## 适用场景

- 重跑实验后检查论文摘要、正文中的数字是否需要更新
- 提交前确保图件与生成它的结果数据一致
- 在 CI 中自动校验论文数字并输出 SARIF

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: 91.2. paperlock finds every number in your `.tex` that no longer matches your results files,
> L15: No model decides anything: it compares the text in your paper with the value in your JSON or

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `607a212566d0` · [字段定义](../../DATASET.md)*
