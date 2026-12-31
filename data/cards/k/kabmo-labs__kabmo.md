# kabmo-labs/kabmo

⭐ 17 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/kabmo-labs/kabmo) · [官网](https://kabmo-labs.github.io/kabmo) · 组织维护

**AI 编程 agent 的 Web 控制台与诊断工作台**

运行在 Bun 1.5+ 上的单进程 Web 控制台（Elysia + Preact），默认接入 omp（Oh-My-Pi）编程 agent，并可并排连接 Claude Code、Codex、OpenCode 等 17 种 ACP agent 及用户自定义 ACP harness。读取 agent 自身的会话数据（omp JSONL、项目注册表、子代理转录）折叠为实时视图，并通过同一通道写回。提供会话侧栏、流式时间线、文件面板、搜索、源码控制、PTY 终端、上下文与遥测等十一个插件化面板；支持会话中途转向、fork/子会话编排、定时任务、自更新与本地语音听写。omp 二进制是前置条件，Kabmo 不会代为安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单进程：API、客户端包与 agent 事件 WebSocket 共用一个监听器（SSE 兜底）
- 17 种 ACP harness 并排接入，能力探测而非硬编码（如 fork 仅在 agent 声明 session/fork 时出现）
- 会话中途转向（prompt 送入运行中的 turn）、fork、子会话与 @harness 编排
- 十一个右面板视图均为插件，63 套主题与 surface/icon 双外观轴

## 适用场景

- 在一个仪表盘中同时查看和审计多个 AI 编程 agent 的自治会话
- 在会话运行中途插入指令而不取消当前回答
- 查看 agent 的上下文窗口占用、缓存命中率与每模型 token 花费
- 通过定时任务在指定时区后台运行 agent 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Web console and diagnostic workbench for AI coding agents.
> L61: - **Many harnesses, one console.** `omp` over RPC is the default; seventeen ACP agents sit beside it
> L54: The web app over a live agent install. It is not a terminal wrapper: Kabmo reads the agent's own

## 星数曲线

```mermaid
xychart-beta
    title "kabmo-labs/kabmo 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-15", "2026-12-23", "2026-12-31"]
    y-axis "stars" 13 --> 18
    line [14, 15, 16, 17, 17]
```

2026-12-01 14 → 2026-12-31 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1aaf56791f33` · [字段定义](../../DATASET.md)*
