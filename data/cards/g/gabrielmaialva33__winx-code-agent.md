# gabrielmaialva33/winx-code-agent

⭐ 41 · Rust · MIT · 推送 2026-11-30 · [GitHub](https://github.com/gabrielmaialva33/winx-code-agent) · [官网](https://crates.io/crates/winx-code-agent) · 个人维护

**让远程 AI agent 通过 MCP 接入本地开发环境的运行时**

用 Rust 编写的 MCP 运行时，将无法直接访问用户机器的远程 AI agent（如 ChatGPT 及其他 MCP 客户端）连接到本地或远程开发环境。核心机制：winxd 守护进程管理控制平面，每个会话由 winx-guardian 持有 PTY，HTTP 断连后会话可恢复；提供持久 shell 会话、令牌预算的文件读取、单一 EditFiles 受控编辑协议、tree-sitter 代码导航，以及三种权限模式（完全/只读/命令白名单）。主部署路径为 Streamable HTTP（默认仅回环绑定、强制 bearer token），stdio 供本地客户端使用。作者说明它面向不在本机的 agent，不替代 Claude Code、Codex 等本地工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PTY 会话跨 HTTP 断连、客户端重启与适配器升级保持存活
- 三种工作模式（wcgw/architect/code_writer）与 tree-sitter 命令白名单解析
- 单一 EditFiles 工具：计划/提交引擎、原子写入、校验与撤销
- tree-sitter CodeMap 支持 13 种语言的符号导航，输出按 token 预算裁剪

## 适用场景

- 让 ChatGPT 等云端 agent 在我的本地开发环境里执行命令和改代码
- 多个 MCP 客户端共享同一个开发环境的持久会话
- 对 agent 可执行的命令做白名单限制，按只读或受限模式运行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15:  An MCP runtime that connects remote AI agents to the development environments they cannot reach on their own.
> L26: Winx is an **MCP runtime that connects remote AI agents** (ChatGPT and other MCP clients) to local or remote
> L29: a hardened **Streamable HTTP** endpoint; stdio remains fully supported for local MCP clients.

## 星数曲线

```mermaid
xychart-beta
    title "gabrielmaialva33/winx-code-agent 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-20", "2026-11-27", "2026-12-06"]
    y-axis "stars" 37 --> 42
    line [38, 39, 40, 41, 41]
```

2026-11-06 38 → 2026-12-06 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `2b9c5fb549bd` · [字段定义](../../DATASET.md)*
