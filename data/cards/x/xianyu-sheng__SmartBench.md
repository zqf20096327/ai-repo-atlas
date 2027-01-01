# xianyu-sheng/SmartBench

⭐ 52 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/xianyu-sheng/SmartBench) · [官网](https://xianyu-sheng.github.io/SmartBench/) · 个人维护 · 中文 README

**证据约束的代码 bug 诊断工作台：LLM 提假设、静态证据定裁决**

面向代码缺陷审计的 Python 工作台：确定性分析器（规则、类型证据、CFG/ICFG）持有源码事实，LLM 仅能提出假设，须经 resolver/validator 绑定回真实操作与控制流才能成为 finding，无法绑定的结论保留 unknown/abstained 状态。提供 unified（无 LLM 确定性分析，输出 JSON/SARIF）与 quick（证据门控 LLM 评审）两条路径，以及 25 案例的前后快照回归语料。README 声明其为 public beta，未建立未知 bug 的精确率/召回率，普通流程为只读、不改仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 证据门控流水线：Proposer→Critique→Judge，未绑定事实的结论保持 unknown/abstained
- 确定性 unified 分析无需 LLM，输出 JSON 与 SARIF，默认退出码 0
- 25 案例前后快照回归（50/50）与 6 个真实上游 bug 报告（含已合并修复）
- Python 3.10+ 库与 CLI 双形式，报告遵循 smartbench.report/v1 版本化 Schema

## 适用场景

- 对仓库做人工复核的受控缺陷审计
- 在 CI 中按阈值门控规则性 finding
- 复现已知并发与资源生命周期缺陷的对照实验
- 提交上游前检查 finding 是否已在其他分支被修复

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L15: **Evidence-constrained code diagnosis.** Deterministic analyzers own the source facts; an LLM may only *propose* hy
> L17: > The trust boundary is the product: **a model can be wrong, but it cannot turn a wrong claim into a finding.**
> L71: |Evidence-gated LLM review|defects outside the built-ins (panic paths, branch-specific leaks, concurrency call site

## 星数曲线

```mermaid
xychart-beta
    title "xianyu-sheng/SmartBench 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-23", "2026-12-27", "2027-01-01"]
    y-axis "stars" 25 --> 55
    line [27, 53, 45, 52, 52]
```

2026-12-14 27 → 2027-01-01 52（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `abffcf72047f` · [字段定义](../../DATASET.md)*
