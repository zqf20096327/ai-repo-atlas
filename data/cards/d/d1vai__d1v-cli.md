# d1vai/d1v-cli

⭐ 25 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/d1vai/d1v-cli) · [官网](https://www.d1v.ai) · 组织维护 · 中文 README

**Rust 编写的本地 coding-agent 守护进程：关窗后会话仍持续运行**

d1vd 是以 Rust 实现的开源 coding-agent 守护进程，会话与后台任务驻留在守护进程中，关闭应用或终端后继续运行，客户端重连后从断点恢复。每次工具调用先落盘再执行，kill -9 后会话标记中断且不重放。模型接入支持任意 OpenAI/Anthropic 兼容端点、Ollama 与 LM Studio（免登录），也可将已安装的 coding-agent CLI 用作模型。提供桌面应用、CLI 与 Chrome 扩展三种客户端，d1v 命令另可部署到 d1v.ai。macOS 有 Seatbelt 沙箱，Windows/Linux 无沙箱。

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

- 守护进程承载会话，关闭窗口/应用后台任务继续运行，重连续接
- 崩溃安全：工具调用先记录后执行，中断会话保留历史
- 任意 OpenAI/Anthropic 兼容端点 + Ollama/LM Studio 免登录本地接入
- MCP（stdio 与 Streamable HTTP）、rewind 文件恢复、headless 一次性运行供脚本/CI

## 适用场景

- 关闭终端后让编码 agent 在后台继续完成任务
- 用 Ollama/LM Studio 本地模型驱动编码 agent，无需账号与 API key
- 在 CI 脚本中用 headless 模式跑一次性代码审查
- 接入仓库 .mcp.json 定义的 MCP 服务器扩展 agent 工具

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17:  <code>d1vd</code> is an open-source coding-agent daemon in Rust. Sessions and their background
> L36: - **Bring your own model.** Any endpoint that speaks OpenAI Chat Completions, OpenAI Responses
> L220: This is one Rust workspace. Clients talk to the daemon in JSON-RPC 2.0 over a Unix socket,

## 星数曲线

```mermaid
xychart-beta
    title "d1vai/d1v-cli 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 24 --> 27
    line [25, 26, 25, 25]
```

2026-12-23 25 → 2026-12-26 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `6139bfd5cd2a` · [字段定义](../../DATASET.md)*
