# beiduqichonghua/strategy-radar

⭐ 3 · Python · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/beiduqichonghua/strategy-radar) · 个人维护

**行业筛选与职业策略的 Agent Skill 方法论包**

将“哪个行业值得进入”转化为三个可核查数字（热度评分、利润池位置、收入分布）的工作流仓库：SKILL.md 入口定义两种模式与五条分析原则，11 份方法论手册覆盖行业分析流程，另含两段可运行代码——5 项 0–2 分制热度过滤器（含订单/FID 一票封顶规则）和基于饱和曲线加贴现累加的收入模型 CLI，输出第 10 年中位数、P10 与 20 年贴现总额。遵循 Agent Skills 约定，可装入 Claude Code 等兼容客户端或直接贴入聊天系统提示词。数据为 2025–2026 量级估计，非投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md + YAML frontmatter 遵循 Agent Skills 约定
- 11 份方法论手册与五条分析原则
- 热度过滤器与收入模型 CLI 两段可运行代码
- 收入模型输出中位数、P10 与 20 年贴现总额三数字

## 适用场景

- 为行业选择决策生成可证伪的排序与失效条件
- 量化估算某职业路径的长期收入分布
- 把职业策略方法论接入 Claude Code 等 agent 客户端

## 场景标签

 · 领域:职业规划/研究方法论

## 证据(README 行号)

> L30: This repo follows the **Agent Skills** convention (`SKILL.md` + YAML frontmatter), so any compatible client can loa
> L44: ├─ SKILL.md                  entry point: two modes, five principles, output rules
> L45: ├─ references/               11 methodology handbooks

## 星数曲线

```mermaid
xychart-beta
    title "beiduqichonghua/strategy-radar 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9abb0635094e` · [字段定义](../../DATASET.md)*
