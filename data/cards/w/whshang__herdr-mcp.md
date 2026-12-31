# whshang/herdr-mcp

⭐ 13 · Rust · 推送 2026-12-28 · [GitHub](https://github.com/whshang/herdr-mcp) · [官网](https://whshang.github.io/herdr-mcp/) · 个人维护 · 中文 README

**让 ChatGPT/Claude/Grok 网页对话读写本地文件的 MCP 连接器**

独立运行的本地 MCP 服务：通过 Cloudflare Worker 作公网入口，让 ChatGPT、Claude、Grok 等网页对话经自定义 Connector 安全访问用户电脑，执行文件读写、Git、运行命令与测试，共 18 个确定性 MCP 工具；本机零公网入站端口，多设备按 device_id 路由并 fail-closed。终端运行时（Herdr TUI/App、rex、tmux、内置 pty）均为可选，不装也能独立使用。复杂任务可派发给 Codex、Claude Code、Cline 等本机 Agent。macOS/Linux 为 Production，Windows 为 Candidate，WSL 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 个确定性 MCP 工具覆盖文件读写、Patch、Git 与测试
- Cloudflare Worker 中转实现多台工作站群控且无公网入站端口
- 基于 GitHub Release Sigstore 签名校验的一键自更新与回滚
- 复杂任务可派发给 Codex、Claude Code、Cline 等本机 Agent

## 适用场景

- 在 ChatGPT 网页对话中直接操作本地项目的 Git 与测试
- 一套入口同时管理多台 macOS/Linux/Windows 工作站
- 让网页 AI 会话与本地 Coding Agent 协作接力任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: 独立运行的通用本地开发服务：无需绑定单一终端，即可让 ChatGPT、Claude、Grok 等 Web AI 在你自己的电脑上读写文件、使用 Git、运行命令和测试，并按需接入内置 `pty`（macOS/Linux/Window
> L73: - **确定性工具 + 多 Coding Agent 协同。** 读写、Patch、Git、测试直接走 18 个确定性 MCP 工具；复杂任务可派发给 Codex、Claude Code、Pi、Cline、OpenCode 等任意

## 星数曲线

```mermaid
xychart-beta
    title "whshang/herdr-mcp 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-31"]
    y-axis "stars" 10 --> 14
    line [11, 13, 13]
```

2026-12-02 11 → 2026-12-31 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `cb2590e94a1a` · [字段定义](../../DATASET.md)*
