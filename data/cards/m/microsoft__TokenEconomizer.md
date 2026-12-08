# microsoft/TokenEconomizer

⭐ 8,455 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/microsoft/TokenEconomizer) · 组织维护

**为编码 Agent 会话做黑盒成本控制的插件**

TokenEconomizer 是一个以插件形式运行在 Claude Code、Codex、GitHub Copilot CLI 与 Pi 上的成本控制工具，面向在固定仓库中反复使用编码 Agent 的开发者。它不修改 Agent 本身，而是跨会话学习仓库经验：micro-skills 沉淀经三次会话确认的仓库事实并在会话开始注入上下文；tool pruning 通过 Agent 自身设置剔除持续未用的工具；loop guard 用 judge 模型检测卡死的轮次并注入重定向提示，最多每轮一次，从不自行终止会话。模型调用走用户既有登录，学习数据保存在本机 ~/.tokeneconomizer。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种机制：micro-skills、tool pruning、failure-loop intervention，均可单独开关
- 作为 Claude Code / Codex / Copilot CLI / Pi 的插件运行，不改 Agent 本身
- 成本按缓存计价统计且计入插件自身模型调用，学习数据留在本机
- 每个动作一行播报，插件任一部分失败时会话照常继续

## 适用场景

- 在同一个仓库反复使用编码 Agent 时降低重复成本
- 防止 Agent 在同一报错上陷入失败循环
- 减少每次请求都发送从未使用工具的 token 开销

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L33: TokenEconomizer makes coding agents cheaper to run in the repositories you work in often,
> L57: TokenEconomizer is a plugin for **Claude Code**, **Codex**, the **GitHub Copilot CLI** and **Pi**,
> L79:  TokenEconomizer: the plugin keeps what it knows about a repository and applies micro-skills, tool pruning and fail

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/TokenEconomizer 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4886 --> 8752
    line [5208, 5642, 5733, 5909, 6055, 6111, 6377, 7144, 7487, 7656, 7771, 7842, 7903, 7955, 8030, 8113, 8145, 8167, 8204, 8243, 8281, 8324, 8338, 8369, 8396, 8430, 8430]
```

2026-11-08 5,208 → 2026-12-08 8,430（+3,222）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `e5632d0b431e` · [字段定义](../../DATASET.md)*
