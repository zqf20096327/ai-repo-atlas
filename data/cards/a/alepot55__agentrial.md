# alepot55/agentrial

⭐ 21 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/alepot55/agentrial) · 个人维护

**AI agent 的统计评测框架：多次试验报告通过率与置信区间**

对 AI agent 的每个测试重复运行多次，用 Wilson 区间报告通过率及 95% 置信区间，并通过 Fisher 精确检验（含 Benjamini-Hochberg 校正）定位导致通过/失败的步骤差异。提供 YAML 套件与 pytest 插件两种测试写法，内置 LangGraph、OpenAI Agents、CrewAI、AutoGen、smolagents、Pydantic AI 的适配器，支持快照基线回归检查、GitHub Actions 集成、成本/延迟统计、漂移监测与 MCP 工具安全扫描。Python 3.11+，alpha 阶段（0.2.0）。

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

- 多次试验输出通过率与 95% Wilson 置信区间
- Fisher 精确检验定位通过与失败运行的步骤差异
- 快照基线回归检查与 GitHub Action（PR 评论表格）
- 适配 LangGraph、OpenAI Agents、CrewAI、AutoGen、smolagents、Pydantic AI

## 适用场景

- 把 agent 测试纳入 CI，在通过率下降时使构建失败
- 量化非确定性 agent 的真实通过率区间
- 对比不同模型在成本与通过率上的取舍
- 扫描 MCP 工具配置中的提示注入等风险

## 场景标签

`模型评测` `MLOps` · 领域:评测与运维

## 证据(README 行号)

> L3: agentrial runs each test of an AI agent many times and reports the pass rate with its 95 percent confidence interval
> L93:  LangGraph, CrewAI, OpenAI Agents and other frameworks
> L151:  In GitHub Actions

## 星数曲线

```mermaid
xychart-beta
    title "alepot55/agentrial 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-15", "2026-12-26"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-27 20 → 2026-12-26 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9632ce3324dc` · [字段定义](../../DATASET.md)*
