# mantou132/browser4agent

⭐ 59 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mantou132/browser4agent) · [官网](https://browser4agent.xianqiao.wang/) · 个人维护 · 中文 README

**让 AI agent 通过 MCP/CLI 操控你真实登录的浏览器**

由浏览器扩展 + 本地 Native Host 组成的桥接工具：Claude Code、Codex、Cursor 等 agent 经 MCP 或 CLI Skill 连接到用户日常使用的 Chrome/Edge/Firefox，直接在已打开的标签页与登录会话中读取页面、Cookie、localStorage、报错与截图，并可执行脚本与 CDP 命令。提供类 Tampermonkey 的站点级 page tools 市场，返回结构化数据以减少 token 消耗；内置敏感域名拦截、会话日志与本地通信（无云中转）。安装方式为商店扩展加 Homebrew/WinGet/Scoop 的 CLI。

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

- 经 MCP 或 CLI Skill 连接任意 agent，支持 Chrome/Edge/Firefox，无厂商锁定
- agent 直接使用现有登录会话，无需在无头浏览器重新认证
- 站点级 page tools 市场与 WebMCP 支持，按当前标签页 URL 过滤可用工具
- 本地通信无遥测，提供敏感域名拦截与工具调用日志等防护

## 适用场景

- 让 coding agent 操作我已登录的网页完成测试与调试
- 检查页面报错、Cookie、localStorage 与截图
- 为常用站点订阅结构化 page tools 供 agent 调用

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Let any AI agent use your real browser.** Claude Code, Codex, Cursor, VS Code, Zed and Antigravity connect throug
> L22: - **Local and private.** The Native Host and browser extension communicate directly on your machine — no cloud rela
> L85: The MCP connection and CLI Skill reach the same local Native Host, which talks to the extension over Native Messagi

## 星数曲线

```mermaid
xychart-beta
    title "mantou132/browser4agent 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 43 --> 60
    line [44, 54, 57, 59]
```

2026-12-21 44 → 2026-12-26 59（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `3e8b5e6f8721` · [字段定义](../../DATASET.md)*
