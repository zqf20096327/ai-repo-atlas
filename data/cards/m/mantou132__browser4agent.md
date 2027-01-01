# mantou132/browser4agent

⭐ 61 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mantou132/browser4agent) · [官网](https://browser4agent.xianqiao.wang/) · 个人维护 · 中文 README

**让 AI agent 经 MCP/CLI 操作用户真实登录浏览器**

由浏览器扩展与本地 Native Host 组成的桥接工具：Claude Code、Codex、Cursor、VS Code、Zed 等 agent 客户端通过 MCP 或 CLI Skill 连接到 Chrome、Edge、Firefox，复用用户已打开的标签页与登录会话。提供站点级 Page Tools（类 Tampermonkey 的工具集市场）、WebMCP 工具发现、页面内容/cookie/localStorage/截图/CDP 访问，通信仅限本地、无遥测。安装方式含浏览器商店扩展、Homebrew/WinGet/Scoop、手动加载与源码构建。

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

- 通过 MCP 或 CLI Skill 连接多款 agent 客户端与三款浏览器
- Page Tools 返回结构化数据，Toolset Market 类 Tampermonkey 分发
- 直接复用已登录会话，无需 headless 浏览器重新认证
- 本地 Native Messaging 通信，无云中转、无遥测

## 适用场景

- 让 Claude Code 等编码 agent 直接操作我已登录的网页
- 为特定站点订阅 Page Tools 让 agent 拿到结构化数据
- 本地自动化场景下控制 agent 可访问的标签页数量

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Let any AI agent use your real browser.** Claude Code, Codex, Cursor, VS Code, Zed and Antigravity connect throug
> L19: - **Any agent, any browser.** Works with MCP clients out of the box and via the CLI Skill for agents without MCP; s
> L96: The MCP connection and CLI Skill reach the same local Native Host, which talks to the extension over Native Messagi

## 星数曲线

```mermaid
xychart-beta
    title "mantou132/browser4agent 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 43 --> 62
    line [44, 54, 57, 59, 60, 61, 61]
```

2026-12-21 44 → 2027-01-01 61（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `3313554bcff5` · [字段定义](../../DATASET.md)*
