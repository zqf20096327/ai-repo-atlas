# mantou132/browser4agent

⭐ 61 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mantou132/browser4agent) · [官网](https://browser4agent.xianqiao.wang/) · 个人维护

**让 AI Agent 通过 MCP/CLI 使用本地已登录的真实浏览器**

由浏览器扩展与本地 Native Host 组成的桥接工具：Claude Code、Codex、Cursor 等支持 MCP 的客户端或无 MCP 的 Agent（通过 CLI Skill）连接 Chrome/Edge/Firefox，复用现有标签页与登录会话。Agent 可读取页面内容、Cookie、localStorage、报错与截图，执行脚本并发送 CDP 命令；站点级 Page Tools 以工具集市场形式分发，返回结构化数据减少长页面解析开销。通信仅限本机回环地址，无云端中继与遥测；README 提示提示注入为主要风险，支持敏感域名屏蔽与工具调用日志。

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

- 支持 MCP 与 CLI Skill 两种接入方式，兼容三大主流浏览器
- Page Tools 按 URL 匹配返回结构化数据（如 YouTube 字幕、评论线程）
- 复用用户已登录的浏览器会话，无需无头浏览器重新认证
- 本地运行：仅监听 127.0.0.1，无遥测，敏感域名可屏蔽

## 适用场景

- 让 Agent 直接操作我已登录的网站完成浏览任务
- 用站点专属 Page Tools 让 AI 摘要 YouTube 视频或长评论串
- Web 开发中让 Agent 检查页面报错、Cookie 与网络请求

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Let any AI agent use your real browser.** Claude Code, Codex, Cursor, VS Code, Zed and Antigravity connect throug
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `140901856664` · [字段定义](../../DATASET.md)*
