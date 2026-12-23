# invertibleMatrix/filament

⭐ 71 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/invertibleMatrix/filament) · [官网](https://filamentdev.com) · 个人维护

**开发者的 agent 桌面运行环境：任意模型/编码代理共享一份记忆**

面向开发者的开源 agent harness：Windows/macOS/Linux 桌面应用与 Linux 服务器版。自带编码 agent 可接任意有 key 或订阅的模型，Claude Code、Codex、Cursor 等在用户已有套餐下运行其中；任务图拆解工作，各片段在独立 git worktree 中并行完成；所有模型与代理共享一份本地加密记忆；并暴露 Anthropic/OpenAI 格式的本地 API 供其他工具接入。支持故障转移、mid-turn 纠正、变更 diff 与 Undo。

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

- 多编码代理（Claude Code/Codex/Cursor/ACP）同项目并行，各自 git worktree 隔离
- 全模型/代理共享一份本地加密记忆，可确认/更正/退役条目
- 本地 API 一个端口以 Anthropic/OpenAI 格式接入已连接的全部模型与代理
- 故障转移：provider 忙或拒答时自动切换列表中的下一个模型

## 适用场景

- 把一个大任务拆成任务图，多个编码代理并行完成
- 在本地给任意 SDK/客户端提供统一的多模型入口
- 跨会话保留项目规则与既往发现，避免重复交代
- 导入 Claude Code/Codex/Cursor 历史会话并换模型继续

## 场景标签

`编码 Agent` `Agent 记忆` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: Filament is an open-source agent harness for developers: a desktop app for Windows, macOS and Linux, and a server f
> L26: Filament is three things, in the order you will meet them:
> L33: 3. **A local API for your other tools**: one address on your computer for any Anthropic- or OpenAI-format client, w

## 星数曲线

```mermaid
xychart-beta
    title "invertibleMatrix/filament 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 12 --> 76
    line [17, 22, 30, 32, 34, 35, 45, 49, 53, 55, 60, 64, 66, 67, 68, 69, 70, 71, 71]
```

2026-11-24 17 → 2026-12-23 71（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9e44b48d7eec` · [字段定义](../../DATASET.md)*
