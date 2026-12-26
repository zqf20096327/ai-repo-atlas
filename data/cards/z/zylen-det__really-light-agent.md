# zylen-det/really-light-agent

⭐ 3 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/zylen-det/really-light-agent) · 个人维护

**轻量级终端编码 agent：多前端共享会话，支持 MCP 与 ACP**

用 Go 编写的轻量 agent CLI/TUI，内置文件读写、grep、shell 执行、网页抓取/搜索/浏览器控制等工具，无需插件。采用单守护进程 + 多前端架构（TUI、Web UI、ACP 客户端），可关闭 TUI 后从其他客户端重连同一会话；支持会话历史树、分支与 fork、输出自动压缩。通过 /connect 接入模型供应商，/mcp connect 挂载 MCP 服务器，/skill 安装技能。Linux 提供安装脚本，Windows 提供可执行文件，源码构建需 Go。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单守护进程多前端架构，客户端共享会话状态与实时流
- 内置 read/write/edit/grep/command/browser 等 9 类工具
- 支持 MCP 服务器（stdio/HTTP）与技能安装
- 会话历史树浏览、分支 fork 与 /jumpto 定位

## 适用场景

- 在终端用自然语言驱动 agent 读写代码和执行命令
- 关闭终端后从 Web UI 或 ACP 客户端重接继续任务
- 接入本地 llama.cpp 或 OpenAI 兼容端点作为模型后端

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A **Really Light Agent** with built-in browser control, web search, and MCP support.
> L44: - **Providers** — Fantasy providers, native Codex, and OpenAI-compatible endpoints including `llama.cpp`.
> L49: One daemon, multiple frontends. Clients attached to the same session share its state and live stream.

## 星数曲线

```mermaid
xychart-beta
    title "zylen-det/really-light-agent 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `073437e53705` · [字段定义](../../DATASET.md)*
