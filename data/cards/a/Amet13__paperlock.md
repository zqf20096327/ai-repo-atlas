# Amet13/paperlock

⭐ 58 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Amet13/paperlock) · [官网](https://amet13.github.io/paperlock/) · 个人维护

**科研写作者的 LaTeX 数字一致性校验 CLI：核对论文数字与实验结果**

Rust 编写的命令行工具，将 `.tex` 论文中标记的数字与 JSON/CSV 结果文件绑定（`paperlock.toml`），通过 `check` 找出与结果不一致的数字并给出文件与行号，`fix` 可自动更正。`bind` 可为已有论文自动发现并写入绑定；图可经 SHA-256 锁定以检测结果变动；支持 W&B/MLflow 导入、SARIF 输出、GitHub Action、CI 集成与 `--json` 机器可读输出。明确声明无模型参与判断，读不了的结果标记为 unverifiable。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `\pl{key}{value}` 标记 + TOML 绑定，check/fix 校验并更正论文数字
- bind 自动发现论文中与结果文件匹配的数字并生成绑定
- figure 的 SHA-256 锁定与 lock 文件，检测结果变动后的过期图
- 支持 SARIF 2.1.0、GitHub Action、CI 集成与 finding-v1 JSON 输出

## 适用场景

- 实验重跑后找出论文摘要、表格中过时的数字并自动更正
- 投稿前在 CI 中校验论文数字与实验结果一致
- rebuttal 阶段用 paperlock diff 对比两个版本间数字的变化
- 检查表格加粗最优值在数据更新后是否仍为最优

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L15: No model decides anything: it compares the text in your paper with the value in your JSON or
> L12: 91.2. paperlock finds every number in your `.tex` that no longer matches your results files,

## 星数曲线

```mermaid
xychart-beta
    title "Amet13/paperlock 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-24"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-12-13 58 → 2026-12-24 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `26ec194d5ed2` · [字段定义](../../DATASET.md)*
