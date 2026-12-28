# brycewang-stanford/StatsPAI

⭐ 400 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/brycewang-stanford/StatsPAI) · [官网](https://brycewang-stanford.github.io/StatsPAI/) · 组织维护 · 中文 README

**面向研究者与 AI agent 的 Python 因果推断/计量经济学工具包**

面向实证研究者的 Python 工具包，一个 `import statspai as sp` 覆盖从回归到 DiD、IV、断点回归、合成控制与双重机器学习的 Stata/R 日常流程，并给出 Stata/R 数值对齐等级。人与 AI agent 调用同一套函数：每个函数带机器可读 schema，内置 MCP server 供 agent 直接调用；study protocol 文件事先声明分析步骤、留痕并可由任何人运行 verify 复核，Claude Code 插件还提供 preflight/audit 检查。需 Python 3.10–3.13，pip 安装，各重型后端为可选 extras。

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

- 人机共用同一 API，每个函数自带机器可读 schema，内置 statspai-mcp server
- study protocol：先声明后估计、全程留痕、verify 命令可复核重跑
- Stata/R 平行例程与数值对齐等级（validation_status 区分 certified/validated/API-stable）
- 15 个离线内置数据集，另 5 个首次使用时按 SHA-256 校验拉取

## 适用场景

- 用 Python 复现已有的 Stata/R 计量分析并交叉核对数值
- 让 coding agent 跑实证分析，同时用 protocol 约束和检查其过程
- 教学场景中在 Colab 打开配套书籍章节笔记本直接运行

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L24: StatsPAI is an agent-native Python toolkit for empirical researchers. One `import statspai
> L131: - Agent-native access: every public function is registered with a

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/StatsPAI 星数(近 13 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-28"]
    y-axis "stars" 387 --> 401
    line [388, 389, 391, 394, 395, 397, 398, 396, 397, 398, 399, 400, 400]
```

2026-11-29 388 → 2026-12-28 400（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5099781fabdb` · [字段定义](../../DATASET.md)*
