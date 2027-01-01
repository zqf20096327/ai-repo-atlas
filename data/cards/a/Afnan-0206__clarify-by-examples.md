# Afnan-0206/clarify-by-examples

⭐ 8 · JavaScript · 推送 2026-12-31 · [GitHub](https://github.com/Afnan-0206/clarify-by-examples) · [官网](https://afnan-0206.github.io/clarify-by-examples/) · 个人维护

**AI 编码助手的技能：用具体示例澄清模糊需求并生成回归测试**

一个面向编码助手（Codex/Claude Code/Cursor/GitHub Copilot）的 agent skill，引导助手先在项目代码与测试中查找答案，决策缺失时用具体示例提出聚焦问题，确认规则后生成回归测试再实施。提供 quick/deep/review/verify/audit 五种模式、离线 HTML playground（无需模型或账号即可运行）、以及 demo 中刻意暴露 bug 的示例。README 声明 v2 试点结果来自合成工单且不代表 v3 在新项目上的表现。运行测试需 Git 与 Node.js 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将模糊工单转化为回归测试的引导式工作流
- quick/deep/review/verify/audit 五种可选模式
- 离线 playground 在本地浏览器运行，无需模型或账号
- 支持将确认的示例保存到 docs/clarify/ 以便跨编辑保留规则

## 适用场景

- 拿到含糊的工单时，让助手先查代码再提问澄清
- 代码评审中找出当前 diff 可能引入的回归
- 核对哪些验收标准真正被测试覆盖

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: **Turn an unclear ticket into a regression test.** This skill guides your coding assistant to check the project for 
> L40: Pick your assistant in the **installation guide**. It includes copyable commands for the v3 snapshot and a manual o
> L44: |Codex|Your account|Install for Codex|

## 星数曲线

```mermaid
xychart-beta
    title "Afnan-0206/clarify-by-examples 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 9
    line [3, 4, 8, 8]
```

2026-12-21 3 → 2027-01-01 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4bb0e23ff390` · [字段定义](../../DATASET.md)*
