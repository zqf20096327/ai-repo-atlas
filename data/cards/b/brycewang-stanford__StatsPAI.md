# brycewang-stanford/StatsPAI

⭐ 400 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/brycewang-stanford/StatsPAI) · [官网](https://brycewang-stanford.github.io/StatsPAI/) · 组织维护 · 中文 README

**面向研究者与 AI Agent 的 Python 计量经济学与因果推断工具包**

StatsPAI 是由斯坦福 REAP 团队维护的 Python 工具包，覆盖回归、DID、IV、断点回归、合成控制、双重机器学习等 Stata/R 常见计量工作流，人机共用同一套函数 API。每个函数提供机器可读 schema，内置 MCP 服务器供 Agent 直接调用；study protocol 机制把分析设计写成文件、执行后可校验，配合 Claude Code 插件在拟合前后做 preflight/audit 检查。估计器与 Stata/R 参照实现做数值对照并标注 validation_status，部分仅有 API-stable 而无数值对照声明。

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

- 人与 AI Agent 调用同一函数 API，函数自带机器可读 schema（sp.list_functions/sp.function_schema）
- 内置 statspai-mcp 服务器与 Claude Code 插件（sp.preflight/sp.audit/sp.guard 运行时检查）
- study protocol：预先声明分析设计，支持 run/approve/verify 校验流程
- 15 个离线数据集与 5 个 SHA-256 校验的在线数据集；2,279 个注册函数、99 个子模块

## 适用场景

- 从 Stata/R 迁移到 Python 做实证计量分析
- 让 AI Agent 执行回归/DID/IV 等估计并事后核查其分析记录
- 教学场景中通过配套免费书籍与 Colab 笔记本学习因果推断方法

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L24: StatsPAI is an agent-native Python toolkit for empirical researchers. One `import statspai
> L131: - Agent-native access: every public function is registered with a
> L29: machine-readable schema, and the bundled MCP server lets an agent call it

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/StatsPAI 星数(近 12 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-30"]
    y-axis "stars" 388 --> 401
    line [389, 391, 394, 395, 397, 398, 396, 397, 398, 399, 400, 400]
```

2026-12-01 389 → 2026-12-30 400（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d8443cc85e34` · [字段定义](../../DATASET.md)*
