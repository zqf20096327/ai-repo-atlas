# mantou132/browser4agent

⭐ 61 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mantou132/browser4agent) · [官网](https://browser4agent.xianqiao.wang/) · 个人维护

**让 AI agent 通过 MCP/CLI 操作你真实登录的浏览器**

由浏览器扩展加本地 Native Host 组成的桥接层：Claude Code、Codex、Cursor、VS Code 等 agent 可经本地 MCP 或 CLI Skill 在用户已登录的 Chrome/Edge/Firefox 标签页中导航、点击、填表、读取内容与执行脚本。核心机制是 Page Tools——按 URL 模式匹配、带输入 schema 的可复用站点脚本，可通过 Toolset Market 订阅分享；另有 Companion Skills 与 WebMCP 工具发现。通信仅走本机 Native Messaging，无云中继。扩展商店提供三浏览器安装包。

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

- 经本地 MCP 或 CLI Skill 连接任意 agent 与用户真实登录的浏览器标签页
- Page Tools 按 URL 模式按需暴露、可经 Toolset Market 订阅分享
- 支持读取页面内容、cookies、localStorage、截图与 Chromium CDP 命令
- 仅本地通信、无遥测，提供敏感域名屏蔽与工具调用日志等防护

## 适用场景

- 让编码 agent 操控已登录网页完成操作与信息读取
- 把重复的站点工作流打包成 Page Tool 复用
- 为无 MCP 能力的 agent 通过 CLI Skill 接入浏览器

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Let any AI agent control your real browser.** Claude Code, Codex, Cursor, VS Code, Zed and Antigravity can naviga
> L91: The MCP connection and CLI Skill reach the same local Native Host, which talks to the extension over Native Messagi

## 星数曲线

```mermaid
xychart-beta
    title "mantou132/browser4agent 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 43 --> 62
    line [44, 54, 57, 59, 60, 61, 61]
```

2026-12-21 44 → 2027-01-02 61（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `3262ccf24cc6` · [字段定义](../../DATASET.md)*
