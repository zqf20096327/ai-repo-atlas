# sota-yang/noeta

⭐ 11 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/sota-yang/noeta) · [官网](https://sota-yang.github.io/noeta/) · 个人维护 · 中文 README

**自托管的 Claude Code 兼容编码 agent 运行时**

noeta 是一个以 Claude Code 形态出现的编码 agent：对模型呈现 Claude Code 的工具、提示规则与请求格式，使既有 Claude Code 的设置、hooks、skills、MCP 服务器与插件可直接复用。底层以事件溯源日志实现任务持久化：多个 worker 指向同一个 Postgres 存储，任一 worker 可接手任意任务，等待人工审批的任务不占用进程。单机可用 SQLite 运行，通过 TUI、CLI、ACP、HTTP API、Python SDK 多种入口访问，模型可配置为 Claude、DeepSeek 或任何 OpenAI 兼容端点。基准报告声明无遥测上传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事件溯源日志：任务崩溃后由其他 worker 从日志断点继续，进行中的工具调用上报为"结果未知"
- Claude Code 兼容：settings/hooks/skills/MCP/插件目录按其格式加载，`make parity` 做离线一致性校验
- 等待审批/子 agent/定时器时任务只存为存储中的一行，不持有进程
- 入口覆盖 TUI、CLI、ACP、HTTP/WebSocket、Python SDK，另有实验性 web 与桌面应用

## 适用场景

- 在多台 worker 机器上自托管可容错的编码 agent 服务
- 复用已有 Claude Code 的 skills 与插件配置切换后端模型
- 在 Python 程序中嵌入 agent 并监听事件流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: **noeta** is a coding agent that looks like Claude Code to the model and runs like a server
> L22: skills, agents, MCP servers and plugins work too. Underneath, every task is a log in a store:
> L31: - 🌐 **Self-host it on many workers.** One Postgres store, any number of `noeta worker`

## 星数曲线

```mermaid
xychart-beta
    title "sota-yang/noeta 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-31"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-26 11 → 2026-12-31 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6a309e7db9be` · [字段定义](../../DATASET.md)*
