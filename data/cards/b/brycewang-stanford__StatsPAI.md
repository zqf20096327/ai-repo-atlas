# brycewang-stanford/StatsPAI

⭐ 400 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/brycewang-stanford/StatsPAI) · [官网](https://brycewang-stanford.github.io/StatsPAI/) · 组织维护 · 中文 README

**给实证研究者的 agent 友好计量经济学/因果推断 Python 工具包**

面向实证研究者的 Python 工具包，用 `import statspai as sp` 覆盖 Stata/R 日常计量工作流：回归、DiD、IV、断点回归、合成控制、双重机器学习等。人与 AI agent 调用同一套函数；每个函数带机器可读 schema，内置 MCP 服务器供 agent 直接调用。研究协议（protocol）先把分析设计写进文件、记录每次估计并支持 verify 复核，使 agent 的运行可检查。数值结果与 Stata/R 对比并分级标注验证状态；提供 Claude Code 插件在运行时检查每次估计调用。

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

- 人与 agent 共享同一 API，函数带机器可读 schema，内置 statspai-mcp 服务器
- study protocol：分析前声明设计，估计全程留痕并支持 verify 复核
- 与 Stata/R 同数据对比的数值一致性分级（certified/validated/API-stable）
- 附带 15 个离线数据集与 5 个按需下载的数据集（SHA-256 校验）

## 适用场景

- 让 Claude Code 等 agent 代跑计量分析并核查其每步估计
- 从 Stata/R 迁移到 Python 做因果推断研究
- 需要预注册式研究协议与可复现估计记录的实证项目

## 场景标签

`科研工具` · 领域:学习与行业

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f581db4997df` · [字段定义](../../DATASET.md)*
