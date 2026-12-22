# alexei-led/claude-router

⭐ 98 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/alexei-led/claude-router) · 个人维护

**Claude Code 插件：按提示难度自动选模型与推理档位**

Claude Code 的模型路由插件：每轮对话先由小型分类器给出难度档位（micro/low/medium/high）与活动类型，再查路由表决定使用哪个模型与 effort，仅在证据充分、上下文匹配且缓存成本可接受时切换，且本身不是代理，请求仍由 Claude Code 发出。路由表全部可配置，提供 cost/balanced/quality 模式、档位锁定、会话成本估算与决策记录。支持 Jev、Clef、OpenAI、Valar 或本地 Ollama 作为分类器；需 Claude Code 与一个分类器凭据。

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

- 每轮提示自动分类并路由到对应模型与 effort 档位
- 支持本地 Ollama 分类器，无需云凭据
- 发送前掩码疑似密钥文本
- 提供用量与成本估算面板及逐轮决策记录

## 适用场景

- 让提交信息等简单任务自动用低配模型以控制成本
- 复杂调试任务自动切到更强模型
- 在 Claude Code 中统计各轮模型选择与估算成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: **A Claude Code plugin that picks a fitting model and effort for each turn, and shows its choice above your prompt.*
> L25: 3. Claude Code sends the request itself. Router selects the model and effort. It is not a proxy.
> L102: |Use DeepSeek, z.ai, MiniMax, MiMo, Kimi or my own endpoint|Providers|

## 星数曲线

```mermaid
xychart-beta
    title "alexei-led/claude-router 星数(近 14 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 45 --> 102
    line [49, 50, 52, 53, 54, 55, 56, 55, 81, 95, 96, 97, 98, 98]
```

2026-11-23 49 → 2026-12-22 98（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ffb741e3eb06` · [字段定义](../../DATASET.md)*
