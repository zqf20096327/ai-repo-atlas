# mindaxis-ai/alchemy-furnace

⭐ 60 · Go · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/mindaxis-ai/alchemy-furnace) · 个人维护 · 中文 README

**构建 AI 人格并融合多人格对话的桌面工作台**

Wails 桌面应用，本地运行 Go 网关、Python 语言引擎与 Next.js UI，数据存于 SQLite。核心机制：将语言模式结构化为 Elixir Pill（可调权重绑定到 Dao Agent），多层编排对话（语义理解→回复预算→人格生成→Humanizer 润色）并附确定性校验；支持多人格融合与圆桌对话，合成过程留有溯源记录。模型调用走设置中配置的 OpenAI 兼容端点，API key 本地加密。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语言模式可结构化为 Elixir Pill 并按权重/顺序绑定到 agent
- 四层对话编排：语义理解、回复预算、人格生成、Humanizer 润色
- 多人格融合与圆桌对话，融合来源与版本可追溯
- 回复前执行数字/URL/代码/提示词泄露等确定性校验

## 适用场景

- 把某种表达风格或技能倾向做成可复用的人格组件
- 观察多个不同人格融合后产生的对话表现
- 与单个 AI 人格一对一持续对话或组织多人圆桌讨论

## 场景标签

`提示工程` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L21: “A sense of personhood” is not imitation, and it is not a handful of personality labels. It comes from reusable, ad
> L71: Alchemy Furnace is a **Wails desktop application**. It runs a Go gateway, Python language engine, and static Next.j

## 星数曲线

```mermaid
xychart-beta
    title "mindaxis-ai/alchemy-furnace 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-29"]
    y-axis "stars" 57 --> 61
    line [58, 59, 58, 59, 60, 60]
```

2026-10-27 58 → 2026-11-29 60（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `aed35f29373a` · [字段定义](../../DATASET.md)*
