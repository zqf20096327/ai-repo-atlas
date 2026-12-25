# mohamed-ashraf-elsaed/claude-agent-sdk-laravel

⭐ 20 · PHP · MIT · 推送 2026-12-01 · [GitHub](https://github.com/mohamed-ashraf-elsaed/claude-agent-sdk-laravel) · [官网](https://mohamedashrafelsaed.com/projects/claude-agent-sdk-laravel/) · 个人维护

**给 Laravel 开发者提供封装 Claude Code CLI 的 Agent SDK**

PHP/Laravel 的 Claude Agent SDK，通过封装 Claude Code CLI 让 Laravel 应用以库的形式调用 AI agent 能力。提供流式与回调式查询、Fluent 选项构建器、系统提示词、四种权限模式及自定义权限回调、12 种 hook 事件、子 agent 委派、schema 校验的结构化输出、会话恢复、MCP 服务器接入、沙箱运行与进程中断控制。依赖 PHP 8.2+、Laravel 12/13、全局安装的 Claude Code CLI 与 Anthropic API key，经 Composer 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 Claude Code CLI，提供文件操作、bash、代码编辑、Web 搜索等工具调用
- 12 种 hook 事件与自定义 canUseTool() 权限回调
- 子 agent、MCP 服务器、结构化 JSON 输出与会话恢复
- 沙箱运行、stderr 监控与进程级中断/生命周期控制

## 适用场景

- 在 Laravel 应用中以库形式构建带工具调用的 AI agent
- 对 agent 工具调用做细粒度权限审批与 hook 注入
- 通过 MCP 接入外部工具并要求模型输出符合 schema 的 JSON

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: Build AI agents with Claude Code as a library in your Laravel applications. This SDK wraps the Claude Code CLI to g
> L16: - Claude Code CLI (`npm install -g @anthropic-ai/claude-code`)

## 星数曲线

```mermaid
xychart-beta
    title "mohamed-ashraf-elsaed/claude-agent-sdk-laravel 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-06", "2026-12-25"]
    y-axis "stars" 18 --> 21
    line [20, 19, 20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `e170114353fa` · [字段定义](../../DATASET.md)*
