# patoles/agent-flow

⭐ 1,864 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/patoles/agent-flow) · [官网](https://marketplace.visualstudio.com/items?itemName=simon-p.agent-flow) · 个人维护

**可视化 Claude Code/Codex agent 编排过程的调试工具**

面向使用 Claude Code 与 Codex 的开发者，实时展示 agent 会话的执行过程：以交互式节点图呈现工具调用、分支与 subagent 协作，支持多会话标签页、时间线与消息转录面板。通过 Claude Code hooks 接收事件流，通过读取 Codex rollout JSONL 文件获取事件；也可指向任意 JSONL 日志回放。提供三种入口：npx 启动的浏览器版、源码运行的 Web 应用、VS Code 扩展。要求 Node.js 20+、pnpm 与 Claude Code CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交互式节点图实时展示工具调用、分支与返回流
- 同时自动检测 Claude Code 与 Codex 两类运行时会话
- 通过 hooks 或 JSONL 日志文件接入事件流
- 提供时间线、文件注意力热图与消息转录面板

## 适用场景

- 调试 agent 工具调用链，追溯出错的决策序列
- 查看 agent 会话的时间消耗，发现冗余分支
- 通过观察执行过程学习编写更好的提示词

## 场景标签

 · 领域:开发者工具/LLM 可视化调试

## 证据(README 行号)

> L11: Claude Code is powerful, but its execution is a black box — you see the final result, not the journey. Agent Flow m
> L22: - **Live agent visualization**: Watch agent execution as an interactive node graph with real-time tool calls, branc
> L23: - **Claude Code + Codex**: Auto-detects sessions from both runtimes concurrently and shows them side-by-side, or re

## 星数曲线

```mermaid
xychart-beta
    title "patoles/agent-flow 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1814 --> 1868
    line [1818, 1820, 1821, 1822, 1823, 1824, 1827, 1832, 1834, 1837, 1841, 1842, 1844, 1845, 1846, 1847, 1848, 1851, 1852, 1856, 1857, 1858, 1861, 1862, 1864]
```

2026-11-27 1,818 → 2026-12-26 1,864（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1c3087f8639c` · [字段定义](../../DATASET.md)*
