# brycewang-stanford/StatsPAI

⭐ 400 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/brycewang-stanford/StatsPAI) · [官网](https://brycewang-stanford.github.io/StatsPAI/) · 组织维护 · 中文 README

**给实证研究者与 AI agent 共用的因果推断/计量经济学 Python 工具包**

面向实证研究者的 Python 计量工具包：以 `import statspai as sp` 提供 Stata/R 风格的回归、DiD、IV、RD、合成控制、双重机器学习等入口，并附 15 个离线数据集。Agent 集成方面：每个函数带机器可读 schema，内置 statspai-mcp 服务器供 MCP 客户端调用；study protocol 机制将分析设计写入文件，估计前需人工批准、估计后可校验重跑，Claude Code 插件可在脚本运行中做 preflight/audit 检查。要求 Python 3.10–3.13，Linux/macOS。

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

- 每个公共函数带机器可读 schema，MCP 服务器供 agent 直接调用
- study protocol：估计前声明设计、人工批准点、可 verify 重跑记录
- Stata/R 语法对齐：vce 语法、reghdfe/fixest 等入口，29 个估计器 SE 与 Stata 18 对齐到 1e-6
- 15 个离线数据集 + 5 个按 SHA-256 校验的在线数据集

## 适用场景

- 从 Stata/R 迁移到 Python 做计量分析
- 让 AI agent 跑回归同时自己审查其分析过程
- 出版前核验估计结果的数值证据等级

## 场景标签

`科研工具` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L24: StatsPAI is an agent-native Python toolkit for empirical researchers. One `import statspai
> L29: machine-readable schema, and the bundled MCP server lets an agent call it
> L101:  `sp.function_schema()`), and the bundled `statspai-mcp` server exposes the

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/StatsPAI 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 384 --> 401
    line [385, 387, 388, 389, 391, 394, 395, 397, 398, 396, 397, 398, 399, 400, 400]
```

2026-11-27 385 → 2026-12-26 400（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4b05a7f7ea4a` · [字段定义](../../DATASET.md)*
