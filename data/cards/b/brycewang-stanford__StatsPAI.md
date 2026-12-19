# brycewang-stanford/StatsPAI

⭐ 398 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/brycewang-stanford/StatsPAI) · [官网](https://brycewang-stanford.github.io/StatsPAI/) · 组织维护 · 中文 README

**面向实证研究者的 Agent 原生因果推断与计量经济学 Python 工具包**

提供覆盖 Stata/R 日常计量工作流的 Python 工具包，包含回归、DID、IV、断点回归、合成控制、双重机器学习等估计器（2,274 个函数、99 个子模块）。人机共用同一 API：每个函数带机器可读 schema，并捆绑 MCP 服务器供 Agent 直接调用；研究协议文件使 Agent 运行可核验。从 PyPI 安装，Python 3.10–3.13，支持 Linux/macOS，内置 15 个离线数据集。Stata/R 数值一致性按函数分等级标注，非全部逐位一致。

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

- 人机共用同一 API，函数自带机器可读 schema，捆绑 statspai-mcp 服务器
- 研究协议：估计前落盘、运行记录完整性与可复现性核验命令
- Stata 风格 vce 语法与 29 个估计器对 Stata 18 的 1e-6 数值锚定
- 15 个离线内置数据集及 5 个首次使用时校验 SHA-256 的真实数据集

## 适用场景

- 让 AI Agent 执行计量分析并保留可核查的运行记录
- 从 Stata/R 迁移到 Python 做实证研究
- 发表前核验估计结果的可复现性与协议一致性

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L24: StatsPAI is an agent-native Python toolkit for empirical researchers. One `import statspai
> L29: machine-readable schema, and the bundled MCP server lets an agent call it
> L82: - Agent-native access: every public function is registered with a

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/StatsPAI 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 374 --> 400
    line [376, 377, 378, 379, 385, 387, 388, 389, 391, 394, 395, 397, 398, 396, 397, 398, 398]
```

2026-11-20 376 → 2026-12-19 398（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d8ad74c6dc86` · [字段定义](../../DATASET.md)*
