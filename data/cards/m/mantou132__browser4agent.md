# mantou132/browser4agent

⭐ 57 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mantou132/browser4agent) · [官网](https://browser4agent.xianqiao.wang/) · 个人维护 · 中文 README

**让任意 AI agent 通过 MCP/CLI 操作真实登录的浏览器**

由浏览器扩展加本地 Native Host 组成的桥接工具：Claude Code、Codex、Cursor 等 agent 通过 MCP 或 CLI Skill 连接到 Chrome、Edge、Firefox 的现有标签页与已登录会话，读取页面内容、cookies、localStorage、报错与截图，并可执行脚本与 CDP 命令。核心机制是站点专属 page tools，以结构化数据返回页面信息，扩展内含工具集市场（类 Tampermonkey 模式），支持 WebMCP。通信仅限本机 Native Messaging，无云端中转与遥测。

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

- agent 经 MCP 或 CLI Skill 直接使用现有标签页与登录会话
- page tools 返回结构化数据，附扩展内工具集市场与 WebMCP 支持
- 本地通信无云端中转，提供域名屏蔽、会话指示与工具调用日志等防护
- CLI 支持单条工具调用转发，可配合 shell 脚本使用

## 适用场景

- 让编码 agent 在已登录的浏览器里读取页面、调试网络请求
- 为无 MCP 的 agent 安装 CLI Skill 以操作浏览器
- 订阅站点专属工具集获取结构化页面数据（如评论串、字幕）

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Let any AI agent use your real browser.** Claude Code, Codex, Cursor, VS Code, Zed and Antigravity connect throug
> L85: The MCP connection and CLI Skill reach the same local Native Host, which talks to the extension over Native Messagi
> L125: MCP Registry: `mcp-name: io.github.mantou132/browser4agent`

## 星数曲线

```mermaid
xychart-beta
    title "mantou132/browser4agent 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 43 --> 58
    line [44, 54, 57, 57]
```

2026-12-21 44 → 2026-12-25 57（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `369b9ffe3356` · [字段定义](../../DATASET.md)*
