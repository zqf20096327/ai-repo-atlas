# invertibleMatrix/filament

⭐ 70 · JavaScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/invertibleMatrix/filament) · [官网](https://filamentdev.com) · 个人维护

**开发者的 agent 运行框架：多模型多编程 agent 共享一份记忆**

面向开发者的开源 agent harness，提供 Windows/macOS/Linux 桌面应用与 Linux 服务器形态。自身编码 agent 可在任意模型上运行，Claude Code、Codex、Cursor 等编程 agent 以用户已有订阅在其中运行；任务以 task graph 拆分，各部分在独立 git worktree 中并行完成并通过检查后落地。所有模型与 agent 共享一份本地加密记忆；另在 127.0.0.1 暴露 Anthropic/OpenAI 格式本地 API，供其他工具接入全部已连接的模型与 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研编码 agent 支持 task graph 拆分与多 agent 并行 worktree 协作
- 所有模型与 agent 共享单一本地加密记忆，可确认/修正/删除
- 127.0.0.1 本地 API 兼容 Anthropic 与 OpenAI 两种格式
- 支持 provider 失败时按列表 failover 到下一模型

## 适用场景

- 把一个大任务拆给 Claude Code、Codex 等多个编程 agent 并行完成
- 让不同模型与 agent 会话间延续项目记忆，不重复交代上下文
- 用统一端口把自己的 SDK/工具接到所有已连接的模型上

## 场景标签

`编码 Agent` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: Filament is an open-source agent harness for developers: a desktop app for Windows, macOS and Linux, and a server f
> L26: Filament is three things, in the order you will meet them:
> L33: 3. **A local API for your other tools**: one address on your computer for any Anthropic- or OpenAI-format client, w

## 星数曲线

```mermaid
xychart-beta
    title "invertibleMatrix/filament 星数(近 16 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-27"]
    y-axis "stars" 31 --> 74
    line [34, 35, 45, 49, 53, 55, 60, 64, 66, 67, 68, 69, 70, 71, 70, 70]
```

2026-11-28 34 → 2026-12-27 70（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c547641e9491` · [字段定义](../../DATASET.md)*
