# alexei-led/claude-router

⭐ 98 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/alexei-led/claude-router) · 个人维护

**为 Claude Code 每轮自动选模型与投入档位的插件**

以 Claude Code 插件形式分发：内置小分类器对每轮输入评定档位（micro/low/medium/high）与活动类型，再按可编辑路由表切换模型与 effort，仅在证据充分、上下文匹配、缓存代价可接受时切换，本身不作代理。分类器可选 Jev（默认）、Clef、OpenAI、Valar 或本机 Ollama 模型；提供桌面状态栏、用量统计与成本估算、/router 系列控制命令，路由决策与原因可查。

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

- 分类器按难度评级并用可编辑路由表切换模型与 effort
- 四种模式：balanced/cost/quality 及 Table/Auto 引擎
- 支持 Jev、Clef、OpenAI、Valar、本地 Ollama 五类分类器
- /router 命令行控制、会话报告与逐轮决策查询

## 适用场景

- 让简单请求走低成本模型、复杂请求走高强度配置
- 在 Claude Code 会话中统计各轮路由去向与成本估算
- 用本机 Ollama 分类器避免提示文本离开本机

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: **A Claude Code plugin that picks a fitting model and effort for each turn, and shows its choice above your prompt.*
> L24: 2. Router looks up the route. It switches only when the evidence is strong enough, the context fits, and the cache 
> L25: 3. Claude Code sends the request itself. Router changes only the model and effort. It is not a proxy.

## 星数曲线

```mermaid
xychart-beta
    title "alexei-led/claude-router 星数(近 15 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 43 --> 103
    line [48, 49, 50, 52, 53, 54, 55, 56, 55, 81, 95, 96, 97, 98, 98]
```

2026-11-22 48 → 2026-12-21 98（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1fe477e3247b` · [字段定义](../../DATASET.md)*
