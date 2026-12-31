# paulfxyz/cheap-inference

⭐ 36 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/paulfxyz/cheap-inference) · 个人维护

**40 个零依赖 Python 工具与 18 章指南：削减 LLM token 成本**

零依赖（仅 Python 标准库）的工具集与配套教程，面向为 LLM 调用付费的开发者。围绕五个杠杆组织：减少加载、减少重做、用脚本校验（0 token）、便宜模型优先路由、扇出+摘要。40 个单文件工具覆盖 token 估算、预算账单、提示词 lint、增量知识库状态/lint、路由阶梯、缓存模拟、批量规划等；工具本身不调用模型与网络。含 151 项 CI 测试、62 个提示词与 174 条技巧，声称经前沿模型两轮审查，发现项公开。MIT 许可，需 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40 个单文件工具全部仅用 Python 标准库，不调用模型或网络
- 五个成本杠杆：load less / redo less / check with code / route cheap / fan out
- 10-rule 引用校验器逐词核对模型写出的引文，0 token
- 18 章指南、62 个提示词、174 条技巧，审查记录公开

## 适用场景

- 查找团队 LLM 用量账单里最费 token 的任务
- 为批量翻译类任务选择便宜模型并配套校验器
- 为常驻提示词制定预算并压缩上下文
- 用脚本校验模型写的 wiki 页面引文是否属实

## 场景标签

`提示工程` `教程课程` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: A tested, zero-dependency Python toolkit (40 tools, 10 workflows) and an 18-chapter field guide for cutting what you
> L31: The 40 tools never call a model or the network, so every check is free. Repairing what a check finds still costs wh

## 星数曲线

```mermaid
xychart-beta
    title "paulfxyz/cheap-inference 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 39
    line [3, 14, 18, 21, 23, 27, 28, 31, 32, 33, 34, 36, 36]
```

2026-12-02 3 → 2026-12-31 36（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `6301a1034514` · [字段定义](../../DATASET.md)*
