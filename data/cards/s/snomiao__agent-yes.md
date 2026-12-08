# snomiao/agent-yes

⭐ 33 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/snomiao/agent-yes) · [官网](https://agent-yes.com) · 个人维护

**驱动多个 agent CLI 的元编排层：自动应答与监督协调**

以 `ay <harness>` 命令包装 Claude Code、Codex 等已安装的 agent CLI：底层 harness 提供模型与工具，agent-yes 补充进程监督、提示词自动应答、会话查看、消息投递、崩溃恢复与多 harness 协调。各实例为独立进程，通过文件（pids.jsonl、FIFO、日志）协调；支持 `ay ls/send` 跨进程查看与发消息、`ay serve` Web 控制台、`ay share` 经 WebRTC/Tailscale 等共享机器。需先自行安装各 harness 并配置认证；README 提示自动应答存在提示注入风险。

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

- 一条命令驱动 Claude Code、Codex、Copilot、Cursor 等多个 agent CLI
- 自动应答常见确认提示并支持崩溃进程自动重启
- ay ls / ay send 对运行中 agent 的列表、过滤与消息投递
- Web 控制台与经 WebRTC/Tailscale/LAN 的多机共享与协调

## 适用场景

- 脚本化长时间运行 agent 任务，无需逐条确认提示
- 在多台机器间共享与协调多个 agent 会话
- 批量监督多个 CLI agent 的运行状态并远程下发指令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: # agent-yes — a meta-harness for agent harnesses
> L9: The underlying harness provides model access, tools, and its coding workflow. agent-yes adds process supervision, pr

## 星数曲线

```mermaid
xychart-beta
    title "snomiao/agent-yes 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-27", "2026-12-08"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-08 32 → 2026-12-08 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `9f0bde7f425d` · [字段定义](../../DATASET.md)*
