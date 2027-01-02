# shamisen-dev/gemini-mcp-hub

⭐ 18 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/shamisen-dev/gemini-mcp-hub) · 个人维护 · 中文 README

**让网页版/手机端 Gemini 通过 MCP 操控 Windows 本机的单文件 Hub**

零依赖 Go 编写的 Windows 单文件 MCP 服务器，通过 Cloudflare Workers 隧道把本机工具暴露给 Gemini 网页/桌面/手机端的「关联应用（Connected Apps）」。提供 34 个内置原生工具（文件读写、grep、Git、PowerShell 终端、后台沙盒桌面、无头浏览器控制等）与可视化自定义工具（PowerShell/CMD/HTTP）。含 Gemini 网页悬浮项目工作区 Chrome 扩展、媒体产物画廊、安全白名单与高危命令二次确认。需 Cloudflare 免费账号部署隧道；面向有 Gemini 付费/任务模式账号的 Windows 用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ~10 MB 单文件 exe，无需 Node.js/Go/Python 即可运行
- 内核级隐藏桌面 WinSta0\GeminiSandbox 实现零打扰后台 Computer Use
- 内置 Cloudflare Workers 永久隧道（SQLite Durable Object 固定地址）
- 可视化创建自定义 MCP 工具并一键启停原生工具

## 适用场景

- 让 Gemini 网页版读写本机文件并执行 Git/终端操作
- 后台沙盒中运行 GUI 软件与浏览器自动化不抢占键鼠
- 按本地项目文件夹归类管理 Gemini 历史对话与产物

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: **零依赖 Go 原生单文件 · 让网页版 / 桌面端 / 手机端 Gemini 拥有本机全能开发与零打扰 Computer Use 能力**
> L103: 2. 打开 **Gemini 网页版 / 桌面端 → 设置 → 关联应用（Connectors）→ `+ 自定义`**，粘贴地址保存（OAuth 两项留空），并把工具权限设为 **「允许」**。
> L44: - **原生工具开关 & 自定义本机 MCP 工具**：34 个内置原生工具均可按需一键启用/停用；更可直接可视化创建 **PowerShell 脚本 / Windows CMD / 本机 HTTP 接口** 自定义 MCP 工具

## 星数曲线

```mermaid
xychart-beta
    title "shamisen-dev/gemini-mcp-hub 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 20
    line [16, 19, 19]
```

2026-12-31 16 → 2027-01-02 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `da05bd4fc296` · [字段定义](../../DATASET.md)*
