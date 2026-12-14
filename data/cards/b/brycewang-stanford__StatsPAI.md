# brycewang-stanford/StatsPAI

⭐ 396 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/brycewang-stanford/StatsPAI) · [官网](https://brycewang-stanford.github.io/StatsPAI/) · 组织维护 · 中文 README

**为实证研究者提供的 Python 因果推断与计量经济学库，兼容 Stata/R 工作流并可供 Agent 调用**

面向习惯在 Stata、R 与 Python 之间切换的实证研究者，提供统一的 Python API 覆盖 OLS、IV/2SLS、高维固定效应、交错 DiD、断点回归、合成控制、匹配、双重机器学习等常用计量流程；遵循 Stata 的 vce() 语法与 R 的 fixest 约定，结果对象支持 .tidy()/.to_latex()/.to_agent_summary() 等输出。每个公开函数注册机器可读 schema，并附带 statspai-mcp 服务器供 MCP 客户端调用。各估计器带 validation_status 标注数值一致性验证程度，部分仅通过已知真值仿真验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,851 个注册函数、93 个子模块，覆盖 Stata/R 常用计量与因果推断流程
- 每个公开函数带机器可读 schema，并捆绑 statspai-mcp 服务器供 MCP 客户端调用
- 内置 14 个可离线加载的数据集，29 个估计器的标准误与 Stata 18 以 1e-6 预算对齐
- 每个函数带 validation_status，区分 certified/validated 与仅 API-stable 的证据等级

## 适用场景

- 把 Stata/R 的回归、DiD、RD 等流程迁移到 Python 一次完成
- 让 Agent 通过 MCP 直接调用计量估计器分析数据
- 交叉核对已有 Stata 代码与 Python 结果的数值一致性
- 教学场景中配合自带数据集演示因果推断方法

## 场景标签

 · 领域:科研工具/计量经济学

## 证据(README 行号)

> L24: StatsPAI is for empirical researchers who would normally jump between Stata, R,
> L43: - Agent-native access: every public function is registered with a
> L117: At a glance: 1,851 registered functions across 93 submodules; 860k LOC (core) + 604k LOC (tests). Run `python scri

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/StatsPAI 星数(近 17 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 372 --> 400
    line [374, 375, 376, 377, 378, 379, 385, 387, 388, 389, 391, 394, 395, 397, 398, 396, 396]
```

2026-11-15 374 → 2026-12-14 396（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d07592e7e78b` · [字段定义](../../DATASET.md)*
