# brycewang-stanford/StatsPAI

⭐ 397 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/brycewang-stanford/StatsPAI) · [官网](https://brycewang-stanford.github.io/StatsPAI/) · 组织维护 · 中文 README

**面向实证研究者的 Python 因果推断/计量经济学库，带 Agent 接口**

由斯坦福 REAP 团队开发的 Python 库，目标是让 Stata/R 的计量经济学与因果推断工作流在 Python 中可用：覆盖 OLS/IV、高维固定效应、交错 DiD、断点回归、合成控制、匹配、双重机器学习等入口，结果对象提供 .tidy()/.to_latex()/.to_agent_summary() 等输出。每个公开函数注册机器可读 schema，并通过捆绑的 statspai-mcp 服务器暴露给 MCP 客户端。限制：README 明确数值证据不均衡，各函数以 validation_status 标注验证程度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,694 个注册函数跨 92 个子模块，附 14 个可离线加载的数据集
- 每个公开函数带机器可读 schema，statspai-mcp 服务器暴露给 MCP 客户端
- Stata/R 语法迁移：vce() 语法、sp.stata()/sp.from_stata()/sp.from_r() 命令转换
- 每个函数携带 validation_status 区分 certified/validated 与 API-stable

## 适用场景

- 把 Stata/R 的回归与因果推断流程迁到 Python
- 让 AI Agent 通过 MCP 调用计量经济学估计器
- 教学中对照 Stata 18 逐数核对教材配套代码结果

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L24: StatsPAI is for empirical researchers who would normally jump between Stata, R,
> L43: - Agent-native access: every public function is registered with a
> L45:  `sp.function_schema()`), and the bundled `statspai-mcp` server exposes the

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/StatsPAI 星数(近 19 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 344 --> 401
    line [362, 348, 367, 371, 372, 374, 375, 376, 377, 378, 379, 385, 387, 388, 389, 391, 394, 395, 397]
```

2026-11-02 362 → 2026-12-05 397（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `e604dcdfa1c5` · [字段定义](../../DATASET.md)*
