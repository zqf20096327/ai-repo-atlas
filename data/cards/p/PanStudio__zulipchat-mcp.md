# PanStudio/zulipchat-mcp

⭐ 33 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/PanStudio/zulipchat-mcp) · [官网](https://pypi.org/project/zulipchat-mcp/) · 组织维护 · 中文 README

**把 MCP 客户端接入 Zulip 聊天的服务器：读写搜索消息**

基于 FastMCP 的 Model Context Protocol 服务器，将 Claude Code、Codex、Gemini CLI 等任意 MCP 客户端接入 Zulip 工作区，使 AI 助手可发送/读取消息、全文搜索历史、解析用户、切换用户与机器人双身份。默认提供 13 个核心工具，--extended-tools 扩展至 53 个；支持 read-only 工具配置、stdio/HTTP 两种传输（HTTP 需 bearer token）、消息缓存与速率感知限流。通过 uvx 从 PyPI 运行，另含 zulipchat-mcp-agents 桥接器把 Zulip 机器人一对一绑定到本机 ACP 编码代理。README 注明宿主经导出配置与假凭据测试，未经在线会话测试。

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

- 13 核心工具默认配置，可扩展至 53 个工具
- read-only 模式（7 个核心读取/23 个扩展读取）
- 用户与机器人双身份切换（switch_identity）
- zulipchat-mcp-agents 桥接器：Zulip 机器人对接本机 ACP 编码代理

## 适用场景

- 在手机上通过 Zulip 私信指挥本机的编码代理干活
- 让 AI 助手总结某个 stream 当天的讨论
- 用自然语言让助手代发团队公告或回复消息

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Model Context Protocol server for Zulip Chat. Connect Claude Code, Codex, PanCode, OpenCode, Copilot, Antigravity C
> L36: ZulipChat MCP bridges any MCP-compatible AI assistant (Claude Code, Gemini CLI, Cursor, Windsurf, etc.) to your Zul

## 星数曲线

```mermaid
xychart-beta
    title "PanStudio/zulipchat-mcp 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-08"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-27 33 → 2026-12-08 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `bfa11a25ae87` · [字段定义](../../DATASET.md)*
