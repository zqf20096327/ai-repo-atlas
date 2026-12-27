# alexei-led/claude-router

⭐ 100 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/alexei-led/claude-router) · 个人维护

**为 Claude Code 每轮自动选择模型与努力档位的插件**

Claude Code 插件，按提示难度与工作类型为每一轮自动选择模型与努力档位：小型分类器先评估该轮 tier 与 activity，Router 再依据路由表决定是否切换，仅当证据充分、上下文合适且缓存成本可接受时才改动。Router 本身不是代理，请求仍由 Claude Code 发送。分类器可选 Jev（默认）、Clef、OpenAI、Valar 或本地 Ollama；桌面 Router 面板展示路由决策，Usage 页给出对照无路由的成本估算（README 声明为标价估计而非实测节省）。通过 Claude Code 插件市场安装，路由表全部可改。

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

- 每轮按 micro/low/medium/high 档位路由到不同模型与努力档位
- 分类器可选 Jev、Clef、OpenAI、Valar 或本地 Ollama（默认不出机）
- /router decisions 与 /router report 展示每轮路由原因与成本估算
- 提供 cost/balanced/quality 模式、tier 钉住与 morethink 等前缀控制

## 适用场景

- 让提交信息等简单轮次跑低档模型、复杂调试轮次跑高档模型
- 查看每轮模型选择的原因与会话成本估算
- 隐私敏感时用本地 Ollama 分类器做路由判定

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: **A Claude Code plugin that picks a fitting model and effort for each turn, and shows its choice above your prompt.*
> L25: 3. Claude Code sends the request itself. Router selects the model and effort. It is not a proxy.

## 星数曲线

```mermaid
xychart-beta
    title "alexei-led/claude-router 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-27"]
    y-axis "stars" 48 --> 102
    line [52, 53, 54, 55, 56, 55, 81, 95, 96, 97, 98, 97, 97]
```

2026-11-28 52 → 2026-12-27 97（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `41a4fa8a1d07` · [字段定义](../../DATASET.md)*
