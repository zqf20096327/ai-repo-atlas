# gaaiyun/joinquant-skill

⭐ 95 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/gaaiyun/joinquant-skill) · 组织维护 · 中文 README

**让 AI 编程助手生成并检查聚宽 A 股回测策略的技能包**

以 Agent Skill、MCP、CLI 三种形式提供的聚宽策略辅助工具：通过中文描述交易规则，由编程助手（Claude Code/Codex/Cursor）生成均线、多因子、ETF 轮动等策略代码；提供 7 个只读 MCP 工具用于查询聚宽 API 文档、生成策略与检查代码，覆盖未来数据引用、停牌/涨跌停判断等问题。安装依赖 Git 与 Python 3.10+，生成的策略需粘贴到聚宽策略编辑器运行回测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 7 个只读 MCP 工具供编程助手查文档、生成与检查策略
- 支持生成均线、多因子、ETF 轮动、动量、均值回归等策略类型
- 代码检查覆盖可疑 API 调用、未来数据引用、停牌与涨跌停遗漏
- 支持用本地数据做因子检验与研报逻辑转策略

## 适用场景

- 用中文描述规则让 AI 生成聚宽回测策略
- 核对 get_price 等聚宽 API 的参数与返回值
- 把研报中的选股逻辑转成策略草稿并回测

## 场景标签

`金融量化` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3:  用中文描述交易规则，让 AI 生成聚宽回测策略。
> L14:  MCP 接入 通过 7 个只读工具，让编程助手查文档、生成策略和检查代码

## 星数曲线

```mermaid
xychart-beta
    title "gaaiyun/joinquant-skill 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 94 --> 96
    line [95, 95]
```

2026-12-03 95 → 2027-01-01 95（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `308c48728ad1` · [字段定义](../../DATASET.md)*
