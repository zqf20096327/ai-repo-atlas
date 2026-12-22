# xianyu-sheng/SmartBench

⭐ 53 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/xianyu-sheng/SmartBench) · [官网](https://xianyu-sheng.github.io/SmartBench/) · 个人维护 · 中文 README

**给代码审计者的证据约束诊断工具：LLM 假设须绑定源码事实**

以确定性静态分析为核心工作台：分析器产出源码事实，LLM 仅在证据门控流程（Proposer→Critique→Judge）中提出假设，resolver/validator 决定假设能否绑定回真实操作与控制流，未绑定则保持 unknown/abstained。支持 Python/Go 深度语义分析、JS/TS 部分支持，输出 JSON/SARIF 报告，提供 25 案例前后快照回归语料，并附真实项目 bug 报告的复现链路。面向评估该架构或执行人工复核审计的用户。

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

- 证据门控：LLM 假设须绑定事实 ID 才能成为 finding，否则保持 unknown/abstained
- 确定性 unified 分析无需 LLM，输出 JSON/SARIF 与退出码门控
- 25 案例/50 快照回归语料与 6 个真实项目 bug 报告链路
- check-branches 对比活跃分支避免重复提交已修复问题

## 适用场景

- 对仓库做只读、需人工复核的受控代码审计
- 在 CI 中按阈值门控确定性规则发现结果
- 复现已知并发与资源生命周期缺陷的前后快照验证
- 提交上游 issue 前检查活跃分支是否已修复

## 场景标签

`多智能体` `代码审查` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L15: **Evidence-constrained code diagnosis.** Deterministic analyzers own the source facts; an LLM may only *propose* hy
> L141: `quick` runs the fused pipeline: `AnalysisSession` → deterministic rules → ProjectReader hypotheses → evidence res
> L166: |`smartbench unified run`|None by default; deterministic rules only|

## 星数曲线

```mermaid
xychart-beta
    title "xianyu-sheng/SmartBench 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-22"]
    y-axis "stars" 25 --> 55
    line [27, 53, 53]
```

2026-12-14 27 → 2026-12-22 53（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `203cc5e676b2` · [字段定义](../../DATASET.md)*
