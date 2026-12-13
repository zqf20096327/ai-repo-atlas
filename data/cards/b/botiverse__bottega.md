# botiverse/bottega

⭐ 234 · TypeScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/botiverse/bottega) · [官网](https://www.npmjs.com/package/@botiverse/bottega) · 组织维护

**让 agent 状态存于应用而非上下文的 AI 编码/任务 agent**

一个 AI agent 运行时：把 agent 的状态保存在「应用」（文件、编辑器、终端、聊天、笔记、任务、日志等）里，上下文只是从应用状态重绘的屏幕，可在毫秒内重建，因此无需压缩长会话。提供 CLI（solve/list/serve 等命令）、macOS 桌面应用和 JSON-lines 驱动的 headless 模式；应用可从路径、仓库或 URL 安装，也可由 agent-app.json 描述 CLI 或 MCP 服务器而成。README 提示其会以用户身份运行 shell 命令并编辑文件，建议在容器或一次性 checkout 中运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 状态存于应用、上下文作为可重绘屏幕，无需压缩会话
- 提供 CLI、桌面应用与 stdin/stdout headless 三种运行方式
- 应用以代码或 agent-app.json 清单分发，兼容 CLI 与 MCP 服务器
- 重建屏幕无需模型调用，并按 provider 缓存价格决策重建时机

## 适用场景

- 给一个项目目录派发任务让 agent 读改文件、跑命令直到完成
- 通过团队聊天让 agent 长期参与协作并保持跨日记忆
- 在其他程序中通过 JSON lines 驱动一个 agent 会话

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L31: bottega keeps none of the agent's state in the context. State lives in apps:
> L58: npm install -g @botiverse/bottega
> L106: `bottega serve` runs one session that a program drives over stdin and

## 星数曲线

```mermaid
xychart-beta
    title "botiverse/bottega 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13"]
    y-axis "stars" 0 --> 255
    line [21, 165, 216, 221, 228, 229, 230, 233, 234, 234]
```

2026-11-30 21 → 2026-12-13 234（+213）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `efda5b1cf45d` · [字段定义](../../DATASET.md)*
