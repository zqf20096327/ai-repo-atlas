# brycewang-stanford/StatsPAI

⭐ 399 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/brycewang-stanford/StatsPAI) · [官网](https://brycewang-stanford.github.io/StatsPAI/) · 组织维护 · 中文 README

**给实证研究者的 Agent 原生因果推断与计量经济学 Python 工具包**

面向实证研究者与 AI agent 的 Python 计量工具包：一个 import 覆盖回归、DiD、IV、断点回归、合成控制、双重机器学习等日常 Stata/R 工作流。核心机制是人与 agent 共用同一套函数 API，每个函数带机器可读 schema，并内置 MCP 服务器供 agent 直接调用；研究协议（study protocol）预先声明分析步骤并记录每次估计，支持 verify 命令核验记录完整性与可复现性。限制：数值与 Stata/R 对齐的证据不均匀，部分函数仅有 API 稳定声明而无数值校验。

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

- 人机共用同一 API，内置 statspai-mcp 服务器供 MCP 客户端调用
- study protocol 预注册分析与审批点，verify 命令核验可复现性
- 1,212/1,355 个估计器与 Stata/R 运行结果对比并记录证据
- sp.guard/preflight/audit 在 agent 脚本运行时校验估计器调用

## 适用场景

- 让 Claude Code 等 agent 执行计量分析并核验其过程
- 从 Stata/R 迁移到 Python 的计量工作流
- 教学中用免费在线书与 Colab 笔记本上手因果推断
- 预注册式实证研究，防止事后挑选回归

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L24: StatsPAI is an agent-native Python toolkit for empirical researchers. One `import statspai
> L29: machine-readable schema, and the bundled MCP server lets an agent call it
> L147:  `sp.function_schema()`), and the bundled `statspai-mcp` server exposes the

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/StatsPAI 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 394 --> 401
    line [395, 397, 398, 396, 397, 398, 399, 400, 399, 399]
```

2026-12-04 395 → 2027-01-02 399（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `77a02ab67b1a` · [字段定义](../../DATASET.md)*
