# alexei-led/claude-router

⭐ 96 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/alexei-led/claude-router) · 个人维护

**为 Claude Code 每轮对话自动选择模型与强度的插件**

以 Claude Code 插件形式运行：每轮提示先由小型分类器评定难度层级（micro/low/medium/high）与活动类型，Router 再按可配置的路由表决定是否切换模型与 effort，并把选择理由显示在提示上方。切换仅在证据充分、上下文匹配且缓存成本可接受时发生，本产品不做代理，请求仍由 Claude Code 发出。分类器可选 Jev（默认）、Clef、OpenAI、Valar 或本地 Ollama 模型；仅所选分类器接收提示文本，发送前对疑似密钥做掩码。费用为列表价估算，项目未提供节省或回答质量的实测结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按轮次自动选择模型与 effort 档位，并在提示上方展示决策与理由
- 分类器可选 Jev/Clef/OpenAI/Valar 或本地 Ollama 模型
- 路由表每条均可在配置中修改，支持 cost/balanced/quality 模式与逐轮 pin/effort 控制
- 提供 Usage 面板估算相对无路由的列表价成本

## 适用场景

- 让 Claude Code 按任务难度自动分配不同档位模型
- 避免手动逐条改模型导致的 prompt cache 重建
- 在对话中查看每轮路由决策与用量估算

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: **A Claude Code plugin that picks a fitting model and effort for each turn, and shows its choice above your prompt.*
> L23: 1. A small classifier rates the turn: a **tier** (how hard) and an **activity** (what kind of work).
> L25: 3. Claude Code sends the request itself. Router changes only the model and effort. It is not a proxy.

## 星数曲线

```mermaid
xychart-beta
    title "alexei-led/claude-router 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 43 --> 100
    line [47, 48, 49, 50, 52, 53, 54, 55, 56, 55, 81, 95, 96]
```

2026-11-19 47 → 2026-12-18 96（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0b9ba0fd8769` · [字段定义](../../DATASET.md)*
