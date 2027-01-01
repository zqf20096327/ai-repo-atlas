# JonathanRReed/Apple-MCPs

⭐ 46 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/JonathanRReed/Apple-MCPs) · [官网](https://jonathanrreed.com/projects/apple-mcps/) · 个人维护 · 中文 README

**让 AI 应用读写 macOS 十个原生应用的 MCP 服务器**

一组 MCP 服务器，通过 AppleScript/Swift helper 让 AI 应用在本机操作 Mail、Calendar、Reminders、Messages、Contacts、Notes、Shortcuts、Files、System、Maps 十个应用，提供统一入口（apple-tools-mcp）与单应用包两种形态。`uvx apple-tools-mcp setup` 一条命令接入 Claude Code/Codex/Claude Desktop/Cursor，提供 read/drafts/full 三级访问控制与 macOS 权限引导，默认 stdio 传输，HTTP 仅限本机回环并要求 bearer token，Claude Desktop 另有 .mcpb 安装包。仅支持 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个统一服务器覆盖十个 Apple 应用，另有单应用独立包
- read/drafts/full 三级访问控制，setup 前预览改动并引导 macOS 权限
- uvx 拉取新版本，doctor 命令可无损检查环境
- HTTP 传输仅监听本机回环并强制 bearer token

## 适用场景

- 让 AI 助手查日程、找空闲时段并起草邮件回复
- 用自然语言管理提醒事项、便签与联系人
- 通过对话搜索文件、查地图路线、运行快捷指令

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: MCP servers that let an AI app use Apple apps on your Mac, covering ten apps through one unified server (Apple-Tools
> L19: You need uv, Xcode Command Line Tools (`xcode-select --install`), and Python 3.11 or later. Run one command to conn

## 星数曲线

```mermaid
xychart-beta
    title "JonathanRReed/Apple-MCPs 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-21", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 36 --> 47
    line [37, 39, 40, 41, 43, 44, 45, 44, 45, 46, 46]
```

2026-12-02 37 → 2027-01-01 46（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8d24b02a241f` · [字段定义](../../DATASET.md)*
