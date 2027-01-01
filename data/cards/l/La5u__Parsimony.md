# La5u/Parsimony

⭐ 14 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/La5u/Parsimony) · [官网](parsimony.lasu.dev) · 个人维护

**度量 AI 编码 agent 净增代码量的评测工具**

Parsimony 基于 benchmark 已发布的补丁统计 AI agent 解决编程任务时新增的代码量：按调用、名称、字面量等语法单元计数，净增减相抵，排除注释、格式化、测试、文档与生成文件；直接使用已发布的解题率数据而不重跑测试，并以人类修复或对照模型作为基准给出比率。内置 SWE-bench Multilingual 榜单（17 个模型/agent 配置、128 个任务），提供 Python 3.12+ 本地运行方式与静态站点预览，多语言分析需额外安装 npm 或 Go 相关依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按语法单元统计净增代码量，排除注释/格式化/测试/文档/生成文件
- 复用已发布解题率，无需重跑测试
- 内置 SWE-bench Multilingual 榜单（17 个配置、128 个任务，4 种语言）
- 支持与人类修复或其他模型对照的 0.9× 式比率呈现

## 适用场景

- 比较不同 agent/harness 在同一任务集上新增代码的多少
- 在无人类修复数据时用其他模型作参照评估某模型补丁规模
- 本地检查某次 SWE-bench 提交的补丁度量结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Parsimony measures how much code AI agents add when they solve programming tasks.
> L15: Parsimony counts calls, names, literals and other syntax units. Adding 30 and removing 10 gives a net change of 20.
> L19: Parsimony uses published solve rates without rerunning tests. The chart uses DeepSWE results from Joel Niklaus's Ha

## 星数曲线

```mermaid
xychart-beta
    title "La5u/Parsimony 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-12", "2027-01-01"]
    y-axis "stars" 12 --> 15
    line [14, 13, 14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ea5735884265` · [字段定义](../../DATASET.md)*
