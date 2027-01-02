# snomiao/agent-yes

⭐ 35 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/snomiao/agent-yes) · [官网](https://agent-yes.com) · 个人维护

**统一驱动多个 agent CLI 的元编排层：启动、监督与协调**

agent-yes 定位为 agent harness 之上的 meta-harness：通过 `ay <harness>` 一条命令驱动 Claude Code、Codex、Copilot、Cursor 等已有 agent CLI，模型访问与工具仍由底层 harness 提供，本产品在其上补充进程监督、提示词自动应答（auto-yes）、会话查看、消息投递、崩溃恢复与多 harness 协调（fleet 管理、named pipe、piped input）。面向在终端/脚本中批量运行编码 agent 的用户。安全提示要求仅在可信仓库使用，因其会自动确认提示并执行命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令驱动多个 agent CLI：`ay claude` / `ay codex` / `ay qwen` 等
- 自动应答常见确认提示，并支持崩溃自动重启与空闲检测
- fleet 管理与消息投递：`ay send`、`ay wake`、named pipe / 管道输入
- 提供 Web 控制台（`ay serve --share`）与原生二进制（Rust）运行路径

## 适用场景

- 在脚本或 CI 中无人值守地运行编码 agent 直到任务完成
- 同时监督和协调多个 agent CLI 会话（fleet 管理）
- 向正在运行的 agent 会话流式投递外部工具的输出消息

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: # agent-yes — a meta-harness for agent harnesses
> L9: The underlying harness provides model access, tools, and its coding workflow. agent-yes adds process supervision, pr
> L100: - **Multi-CLI Support**: Works with Claude, Codex, Copilot, and Cursor CLI tools

## 星数曲线

```mermaid
xychart-beta
    title "snomiao/agent-yes 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-17", "2026-12-24", "2027-01-02"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-12-04 33 → 2027-01-02 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b7117f667003` · [字段定义](../../DATASET.md)*
