# zanetworker/highstakes

⭐ 12 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/zanetworker/highstakes) · [官网](https://zanetworker.github.io/highstakes/) · 个人维护

**为 AI 生成代码排定人工审查优先级的 CLI 工具**

HighStakes 按“会不会出问题”与“出问题多严重”两个维度为仓库内每个文件打分，输出 Harden now / Protect / Stabilize / Routine 四档 posture，并生成审查清单、测试优先级与 AI agent 自治级别（L3–L0）。破坏可能性来自静态分析与 git 历史（churn、复杂度、中心性、事故记录），影响面由 LLM 读取文件评估，也可用 --no-llm 纯静态模式。通过 go install 安装，提供 dashboard、TUI、PR 检查与 GitHub/GitLab CI 集成。不审查代码、不找 bug、不运行测试；评分只在单仓库内比较。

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

- 双评分（静态/git 信号 + LLM blast-radius 评估）生成四档文件 posture
- 为每个 PR 生成待办清单、一键 issue 与合并门禁
- 按路径定义 AI agent 自治级别（auto-merge 到 assist only），导出为 agent policy
- check calibration 用真实修复与事故校准评分，附带 7 仓库基准

## 适用场景

- AI 大量生成代码后决定哪些文件必须人工审查
- 为 AI agent 设置哪些路径可自动合并、哪些只能建议
- 按优先级顺序熟悉大型代码库的阅读路径

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L61: |Scoring|`analyze`: likelihood from churn, complexity, centrality and incidents; impact from an LLM blast-radius re
> L82: Static and git signals give *Will it break?*; an LLM reads each file for *How bad if it breaks?*. The two scores pl

## 星数曲线

```mermaid
xychart-beta
    title "zanetworker/highstakes 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-31"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-02 11 → 2026-12-31 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1074b439877d` · [字段定义](../../DATASET.md)*
