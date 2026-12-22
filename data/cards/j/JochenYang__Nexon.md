# JochenYang/Nexon

⭐ 4 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/JochenYang/Nexon) · 个人维护 · 中文 README

**给开发者的本地优先 agent 工作台：小内核+模型自管上下文**

本地优先的 AI agent harness 与桌面工作台：内核是一个 ReAct 循环，工具集固定为 bash/read/write/edit/grep/find/fetch/websearch/browser 九项，上下文由模型自行编辑 transcript.json 管理，超长时做确定性压缩并重试。Electron 桌面端提供按项目分组的会话、composer 中选择 provider 与模型、四种权限模式（Plan/Confirm/Autonomous/Full access）以及每轮变更记录；支持子 agent 与 Lead/Worker 团队、MCP 服务器等扩展、跨会话记忆、定时任务、SSH 与内置浏览器。无沙箱，bash 以用户权限运行，README 建议在容器/VM 中执行不可信任务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 小内核设计：单一 ReAct 循环 + 模型自管 transcript + 溢出时确定性压缩
- 四种权限模式与文件夹信任门，每次运行前可拦截审批
- 九项固定工具集与子 agent/Agent Teams 协作
- 会话以文件夹形式存储于 NEXON_HOME，可被 CLI 以 --resume 复用

## 适用场景

- 在本地工作区让 agent 自主执行编码/文件任务并逐步审批
- 为不同 provider 与模型建立统一的配置与测试入口
- 通过子 agent 与共享 worktree 做多 agent 协作开发

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L15: Nexon is a personal agent harness and desktop workbench built to work alongside you. It understands intent, plans a
> L47: - **Providers** — Anthropic Messages, Chat Completions and Responses in one profile list; keys in
> L53: - **Extensions** — skills, hooks, commands, MCP servers and plugins installable as one unit; see

## 星数曲线

```mermaid
xychart-beta
    title "JochenYang/Nexon 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-20 3 → 2026-12-22 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f03cb6d6f5f0` · [字段定义](../../DATASET.md)*
