# snomiao/agent-yes

⭐ 34 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/snomiao/agent-yes) · [官网](https://agent-yes.com) · 个人维护

**驱动 Claude Code/Codex 等 agent CLI 的元级监督协调工具**

agent-yes 是一个元级包装器：在 Claude Code、Codex、Copilot、Cursor、Qwen、Grok 等 agent CLI 之上增加进程监督、提示词自动应答（auto-yes）、会话检查、消息投递、崩溃重启与多 harness 协调。底层 harness 提供模型访问与编码工作流，本工具通过 `ay <harness>` 统一驱动，支持终端、脚本、fleet 管理器与 web 控制台四种入口。本地 web 控制台需另装 Portless；每个 agent 是独立进程，通过文件（pids 索引、FIFO、日志）协调。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令驱动多种 agent CLI（ay claude / ay codex / ay qwen）
- 自动应答常见权限/确认提示，任务结束前保持 agent 运行
- ay ls / ay send / ay tail 检查与消息投递运行中的 agent
- 崩溃自动重启、空闲检测退出、跨机器 WebRTC 主机列表

## 适用场景

- 脚本中无人值守地批量运行编码 agent 任务
- 同时管理多个 agent CLI 会话并跨进程发消息
- 多台机器上通过 fleet 与 web 控制台集中监督 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: # agent-yes — a meta-harness for agent harnesses
> L7: Drive Claude Code, Codex, Copilot, Cursor, Qwen, and other agent harnesses through one command: **`ay <harness>`**.
> L9: The underlying harness provides model access, tools, and its coding workflow. agent-yes adds process supervision, pr

## 星数曲线

```mermaid
xychart-beta
    title "snomiao/agent-yes 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-27", "2026-12-17", "2026-12-18"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-19 32 → 2026-12-18 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `00f456018f41` · [字段定义](../../DATASET.md)*
