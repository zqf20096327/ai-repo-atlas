# PanStudio/zulipchat-mcp

⭐ 33 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/PanStudio/zulipchat-mcp) · [官网](https://pypi.org/project/zulipchat-mcp/) · 组织维护

**把 Claude Code 等 MCP 客户端接入 Zulip 聊天的服务器**

基于 Model Context Protocol 的服务器，将 Claude Code、Gemini CLI、Codex 等 MCP 兼容客户端连接到 Zulip 工作区，提供收发消息、全文搜索、用户解析、身份切换等工具；默认 13 个核心工具，--extended-tools 扩展至 53 个，支持 --tool-profile read-only 只读模式。附带 zulipchat-mcp-agents 桥接器，使本地编码 Agent 通过 Zulip 机器人账户被远程对话调用。经 uvx/PyPI 分发，支持 stdio 与 HTTP 传输。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认 13 个核心工具，扩展模式达 53 个，含只读配置档
- 支持 stdio 与无状态 HTTP 传输，带 Bearer 认证与 Host/Origin 校验
- agents 桥接器将 Zulip 机器人与本地 ACP Agent 一一配对
- 双身份：同一会话中在用户与机器人账号间切换

## 适用场景

- 让 AI 助手代我读 Zulip 消息并总结讨论串
- 在手机上通过 Zulip DM 远程指挥本机的编码 Agent
- 以只读模式接入助手，避免误发消息

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Model Context Protocol server for Zulip Chat. Connect Claude Code, Codex, PanCode, OpenCode, Copilot, Antigravity C
> L66: For read-only access, add `--tool-profile read-only`: discovery and execution
> L97: `zulipchat-mcp-agents` bridge serves one Zulip Generic bot per agent that

## 星数曲线

```mermaid
xychart-beta
    title "PanStudio/zulipchat-mcp 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-09"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-27 33 → 2026-12-09 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0a03ecf83301` · [字段定义](../../DATASET.md)*
