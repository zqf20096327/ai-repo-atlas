# mindaxis-ai/alchemy-furnace

⭐ 63 · Go · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/mindaxis-ai/alchemy-furnace) · [官网](https://mindaxis-ai.pages.dev/alchemy-furnace/) · 个人维护 · 中文 README

**桌面工作台：构建具人格的对话 Agent 并进行人格融合实验**

Wails 桌面应用，本地运行 Go 网关、Python 引擎与 Next.js UI，数据存于本地 SQLite。核心机制是将语言模式蒸馏为可组合的 Elixir Pill，绑定到 Dao Agent；多枚丹药按权重与顺序融合产生新人格。对话编排分四层：语义理解、确定性响应预算、人格化生成、Humanizer 润色加确定性校验；支持 Skills（仅解析不执行脚本）、MCP 工具逐审批用、本地记忆与引用检索、定时任务。模型调用走 OpenAI 兼容端点，API key 本地加密。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语言模式蒸馏为可组合 Elixir Pill，支持多丹按权重/顺序融合
- 四层对话编排：语义理解→确定性预算→人格生成→Humanizer 校验
- 支持 SKILL.md 技能导入（不执行脚本）与 Streamable HTTP MCP 工具逐步审批
- 确定性校验覆盖数字、URL、代码、回复上限与提示词泄露

## 适用场景

- 构建可长期演进的具人格对话 Agent 并与之聊天
- 将写作风格或思维习惯蒸馏成可复用的丹药
- 让多个不同人格 Agent 围绕主题圆桌讨论
- 通过 MCP 工具接入外部能力并逐条审批调用计划

## 场景标签

`提示工程` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L62: |**Dao Agent** (道人)|The product term for a conversational person with a name, personality, model, and pill bindings
> L76: Alchemy Furnace is a **Wails desktop application**. It runs a Go gateway, Python language engine, and static Next.j
> L88: 1. Install and open Alchemy Furnace. Go to **Settings** to configure a model provider, API key, base URL, and defau

## 星数曲线

```mermaid
xychart-beta
    title "mindaxis-ai/alchemy-furnace 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-12-16", "2026-12-18"]
    y-axis "stars" 58 --> 64
    line [59, 60, 63, 63]
```

2026-11-19 59 → 2026-12-18 63（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `7156e266ea34` · [字段定义](../../DATASET.md)*
