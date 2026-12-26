# snomiao/agent-yes

⭐ 35 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/snomiao/agent-yes) · [官网](https://agent-yes.com) · 个人维护

**驱动 Claude Code、Codex 等 CLI agent 的元管理工具**

agent-yes 定位为 agent harness 之上的元层（meta-harness）：底层的 Claude Code、Codex 等 CLI 提供模型访问、工具与编码工作流，`ay <harness>` 在其上添加进程监督、提示自动应答、会话检查、消息投递、崩溃恢复与跨 harness 协调。可通过终端、脚本、fleet 管理器或 web 控制台使用；每个 `ay <cli>` 是独立进程，通过文件（pids 索引、FIFO、日志）协调而非中央守护进程。安装需要 Bun/npm，被驱动的各 harness 需自行安装并配置认证。README 提示需在可信仓库使用，存在提示注入风险。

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

- 一条命令 `ay <harness>` 驱动 Claude、Codex、Copilot、Cursor、Qwen、Grok 等 CLI
- 自动应答常见确认提示（auto-yes），支持崩溃自动重启与空闲检测
- 每个 agent 拥有命名管道（FIFO），`ay send` 支持外部流式输入投递
- fleet 管理器（ay fleet adopt/forget）与 web 控制台（ay serve --share）

## 适用场景

- 让多个编码 agent 长时间连续运行，无需逐个确认提示
- 用脚本把日志、GitHub 事件等外部流源源不断投递给运行中的 agent
- 集中监督多个 agent 进程的存活、用量与会话日志

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: # agent-yes — a meta-harness for agent harnesses
> L9: The underlying harness provides model access, tools, and its coding workflow. agent-yes adds process supervision, pr

## 星数曲线

```mermaid
xychart-beta
    title "snomiao/agent-yes 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-17", "2026-12-24", "2026-12-26"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-27 33 → 2026-12-26 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `c475594dcc88` · [字段定义](../../DATASET.md)*
