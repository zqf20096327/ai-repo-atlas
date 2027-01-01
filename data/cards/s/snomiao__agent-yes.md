# snomiao/agent-yes

⭐ 35 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/snomiao/agent-yes) · [官网](https://agent-yes.com) · 个人维护

**驱动其他 agent CLI 的元层：启动、自动化、监督与协调多个编码 agent**

agent-yes 是一个元层（meta-harness），通过 `ay <harness>` 命令启动并驱动 Claude Code、Codex、Copilot、Cursor、Grok、Auggie 等 agent CLI。模型访问、工具与编码工作流由底层 harness 提供，本产品在其上增加进程监督、常见提示的自动应答（auto-yes）、崩溃自动重启、空闲检测、命名管道消息投递（`ay send`）、管道输入、会话日志与用量统计，以及跨 harness 的协调（fleet 管理）。可从终端、脚本、fleet 管理器或 web 控制台使用；Linux/macOS 下 `ay` 为原生二进制。README 明确警示自动应答可无确认执行命令，存在提示注入风险，仅应在受信任仓库运行。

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

- 通过 `ay <harness>` 统一驱动 Claude Code、Codex、Copilot、Cursor、Grok、Auggie 等 CLI
- 自动应答常见确认提示、崩溃自动重启与空闲自动退出
- `ay send` 经命名管道向运行中的 agent 投递消息，支持流式 JSONL 管道输入
- fleet 管理命名 agent 角色，`ay serve` 提供 web 控制台与分享链接

## 适用场景

- 在脚本或 CI 中长时间运行编码 agent 并自动处理确认提示
- 用一条命令同时监督多个不同厂商的 agent CLI 进程
- 向运行中的 agent 会话推送消息或订阅事件流
- 通过 web 控制台查看与管理本地 agent 会话

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: # agent-yes — a meta-harness for agent harnesses
> L9: The underlying harness provides model access, tools, and its coding workflow. agent-yes adds process supervision, pr
> L93: - **Multi-CLI Support**: Works with Claude, Codex, Copilot, and Cursor CLI tools

## 星数曲线

```mermaid
xychart-beta
    title "snomiao/agent-yes 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-17", "2026-12-24", "2027-01-01"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-12-03 33 → 2027-01-01 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `8fab9495f855` · [字段定义](../../DATASET.md)*
