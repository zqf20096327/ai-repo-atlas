# m-sanchez/calendo

⭐ 6 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/m-sanchez/calendo) · [官网](https://m-sanchez.github.io/calendo/) · 个人维护

**TypeScript 自然语言日期解析库：把英文转成精确日期区间，含糊时提问**

面向 TypeScript/JavaScript 的自然语言日期解析库：读取用户输入的英文，输出三类结果之一——唯一合理解的精确区间（含起止、精度与规则说明）、含候选选项的澄清问题，或判定无日期。解析结果只由文本、时钟与时区决定，可确定性复现；支持歧义时提问而非猜测、拼写容错、语音听写同音词、时区与夏令时、190 个节日跨历法识别、400+ 时间词表与可配置惯例。无运行时依赖，要求 Node 22+，附 npm CLI、浏览器 bundle 与 JSON Schema 工具定义。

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

- 歧义时返回结构化问题（疑问词、候选区间、建议）而非猜测
- 内置 moment/moment-timezone 数据，无运行时依赖
- 以工具（JSON Schema）形式接入 AI 模型的 function calling 模式
- 支持 190 个节日、400+ 时间词、拼写容错与时区解析

## 适用场景

- 为聊天机器人或 AI 助手解析用户口述的时间范围
- 搜索框与报表过滤器中把自然语言转为精确日期区间
- 日志查询按'过去 90 分钟'这类表述过滤
- 解析含糊日期时向用户展示一键选择器

## 场景标签

 · 领域:开发者工具/自然语言处理

## 证据(README 行号)

> L24: **When a date could mean two things, calendo asks rather than picking one.** It is a natural language date parser f
> L32: Search boxes, chatbots, AI assistants, report filters, log queries: anywhere people type when they mean, calendo tu
> L55: Language models don't know what day it is unless you tell them, and when a date could mean two things they tend to 

## 星数曲线

```mermaid
xychart-beta
    title "m-sanchez/calendo 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-14"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-12 6 → 2026-12-14 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `6e7c5ffc79ea` · [字段定义](../../DATASET.md)*
