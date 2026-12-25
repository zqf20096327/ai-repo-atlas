# d1vai/d1v-cli

⭐ 25 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/d1vai/d1v-cli) · [官网](https://www.d1v.ai) · 个人维护 · 中文 README

**Rust 编写的本地 coding-agent 守护进程，会话不随窗口关闭**

d1vd 是一个用 Rust 实现的开源 coding-agent 守护进程：会话与后台任务存于守护进程而非窗口，应用关闭或崩溃后会话仍在运行并可断线续接；每次工具调用先落盘再执行，崩溃后标记中断不重放。可接入任何 OpenAI/Anthropic 兼容端点、Ollama、LM Studio，或把已安装的 coding-agent CLI 用作模型；支持 MCP、回滚、无头模式跑脚本与 CI，macOS 上以 Seatbelt 沙箱限制 shell 写入。提供桌面应用、CLI 与 Chrome 扩展三类客户端，同一 d1v 命令还可部署到 d1v.ai。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话与后台任务在守护进程中存活，关闭窗口/终端后继续运行
- 崩溃安全：工具调用先写日志再执行，kill -9 后历史保留且不重放
- 支持 OpenAI Chat Completions/Responses、Anthropic Messages 及 Ollama、LM Studio 免登录接入
- MCP（stdio/Streamable HTTP）、会话回滚恢复文件、无头一次性运行

## 适用场景

- 启动长时间运行的编码任务后关闭终端，稍后重连续接
- 在脚本或 CI 中以无头模式一次性执行代码审查
- 通过 Ollama 或 LM Studio 在本地免账号运行 coding agent

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17:  <code>d1vd</code> is an open-source coding-agent daemon in Rust. Sessions and their background
> L36: - **Bring your own model.** Any endpoint that speaks OpenAI Chat Completions, OpenAI Responses
> L42: - **MCP, rewind and headless runs.** MCP servers over stdio and Streamable HTTP, rewind that

## 星数曲线

```mermaid
xychart-beta
    title "d1vai/d1v-cli 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 24 --> 27
    line [25, 26, 25]
```

2026-12-23 25 → 2026-12-25 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `e09a35444cbe` · [字段定义](../../DATASET.md)*
