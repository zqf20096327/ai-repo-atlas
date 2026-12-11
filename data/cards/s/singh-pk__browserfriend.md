# singh-pk/browserfriend

⭐ 4 · Go · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/singh-pk/browserfriend) · [官网](https://browserfriend.pages.dev) · 个人维护

**让 AI agent 以人类节奏操作真实 Chrome 的 MCP 服务器**

面向 MCP 客户端（Claude Code、Codex、Cursor、VS Code 等）的浏览器控制服务器：以真实可见的 Chrome、人类节奏的点击/输入/滚动驱动浏览器，README 称可通过 9 个公开机器人检测测试；以短程序方式输入、仅返回结果以减少 token 消耗；带独立浏览器配置、提示注入内容过滤和沙箱化程序执行。通过 Claude Code/Codex 插件市场或 npx 配置接入，需本机安装 Chrome 与 Node。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以人类节奏操作真实 Chrome，附带曲线鼠标路径与自然打字节奏
- 独立 Chrome 配置文件，登录一次后 agent 保持登录状态
- 页面中针对 AI agent 的提示注入文本在被读取前被截除
- agent 代码在无文件/网络访问的独立进程中运行，有时间/调用/内存限制

## 适用场景

- 让 agent 读取搜索结果、文档、表格并导出 CSV 列表
- 以用户方式点击测试 Web 应用并收集控制台错误与失败请求
- 在已登录的邮箱、CRM、内部工具中执行操作
- 在拦截自动化机器人的网站上以人类节奏输入完成操作

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: **A browser MCP server that lets AI agents use a real Chrome like a person: at a human pace, hard to tell from a per
> L7: Works with Claude Code, Codex, Cursor, VS Code, Claude Desktop, Windsurf, Cline and any other MCP client.

## 星数曲线

```mermaid
xychart-beta
    title "singh-pk/browserfriend 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-10 4 → 2026-12-11 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `813fe7dc0964` · [字段定义](../../DATASET.md)*
