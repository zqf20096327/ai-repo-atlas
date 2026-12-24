# tetsuo-ai/agenc-core

⭐ 150 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/tetsuo-ai/agenc-core) · [官网](https://get.agenc.ag) · 组织维护

**终端编码 agent 框架：任意模型规划、用工具、自查工作**

AgenC Core 是实现 `agenc` CLI 的开源框架，定位为终端里的编码 agent，宣称可配合任意模型提供方。进程模型为 launcher → 本地 daemon → 客户端（React TUI、headless 一次性模式、后台 agent、channel gateway）。内置 Bash、文件读写、apply_patch、web fetch、LSP、MCP、浏览器自动化等工具，提供预算限额、权限模式、可选 OS 沙箱与安全审计命令。默认 provider 为 grok，需用户自备 API key 或登录，无 AgenC 账号体系。MIT 许可，当前版本 0.19.38。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个内置 provider，默认 grok，支持 OpenAI/Anthropic/DeepSeek/Ollama 等
- daemon 进程模型：TUI、headless `agenc -p`、后台 agent、gateway 均为其客户端
- 内置工具含 Bash、文件编辑、LSP、MCP 客户端/服务端与隔离 Chromium 浏览器工具
- 预算限额、权限模式、bubblewrap/Landlock/Seatbelt 沙箱与安全审计命令

## 适用场景

- 在终端里让 agent 查找并修复仓库中的回归问题并跑测试
- 在脚本和 CI 中用 `agenc -p` 以 headless 方式执行任务
- 通过 Telegram/Discord/Slack/WebChat 通道远程跟进后台 agent 会话

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L14: AgenC Core is a coding agent for your terminal. It works with any model
> L56: - **Daemon-backed process model** — launcher → daemon (`app-server`) → TUI /
> L81: - **Built-in tools** — Bash, file read/write/edit, transactional `apply_patch`,

## 星数曲线

```mermaid
xychart-beta
    title "tetsuo-ai/agenc-core 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-21", "2026-12-24"]
    y-axis "stars" 142 --> 151
    line [143, 144, 145, 146, 147, 148, 147, 148, 149, 150, 150]
```

2026-11-25 143 → 2026-12-24 150（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `723bdba8a7c3` · [字段定义](../../DATASET.md)*
