# Amet13/paperlock

⭐ 58 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Amet13/paperlock) · [官网](https://amet13.github.io/paperlock/) · 个人维护

**将 LaTeX 论文数字与实验结果文件绑定核验的 CLI 工具**

Rust 编写的命令行工具，用于科研论文可复现性：在 .tex 中用 \pl 宏标记来自实验的数字，在 paperlock.toml 中声明其对应的 JSON/CSV 结果文件路径，check 命令逐项比对并报告 stale-number、unknown-key、unverifiable 等规则违例，fix 可自动改写。支持 \input/\include 追踪、图表的 SHA-256 锁定、SARIF 输出与 GitHub Action 集成。明确声明不做任何模型判断，读不到结果即报 unverifiable。当前为早期状态，仅支持 JSON/CSV 与 check/fix。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- \pl 宏 + TOML 绑定声明，将论文数字与 JSON/CSV 结果关联
- check/fix 两步：定位不匹配数字并自动改写，附文件与行号
- 图表用 SHA-256 锁定，结果变更即报 stale-figure
- 输出 SARIF 2.1.0 与 finding-v1 JSON，可接入 GitHub code scanning

## 适用场景

- 重跑实验后检查论文摘要与正文数字是否需要更新
- 投稿前批量校验论文中所有实验数字与图表的一致性
- 在 CI 中设置数字不一致即构建失败的门禁

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: 91.2. paperlock finds every number in your `.tex` that no longer matches your results files,
> L15: No model decides anything: it compares the text in your paper with the value in your JSON or
> L23: 1. Wrap each number that comes from an experiment. Put `paperlock sty` in your preamble.

## 星数曲线

```mermaid
xychart-beta
    title "Amet13/paperlock 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-19"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-12-13 58 → 2026-12-19 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8f7e2a0e5dcb` · [字段定义](../../DATASET.md)*
