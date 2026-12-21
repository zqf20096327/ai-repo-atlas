# AmrDab/clawdcursor

⭐ 412 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/AmrDab/clawdcursor) · [官网](https://clawdcursor.com) · 个人维护

**让任意 AI agent 安全控制桌面 GUI 的本地 MCP 服务器**

一个开源（MIT）MCP 服务器：用户已有的 AI 客户端（Claude、Codex、Cursor、本地模型等）连接后获得六个工具，可在 Windows/macOS/Linux 上读取与操作真实桌面。读取顺序为浏览器页面内部、辅助功能树、OCR 文字识别，截图作最后手段；每次操作返回 confirmed/unverified/refused/failed 状态并可要求复核。本身不含模型、不需 API key，所有决策由用户自己的 AI 做出。提供 Stop/Pause 按钮、屏幕状态指示、密码字段不读取、限制按键列表、仅本地绑定 127.0.0.1 加令牌等防护。安装需 Node 20+，通过 npm 分发。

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

- 六个工具以辅助功能树为主、OCR 次之、截图最后的方式读取屏幕并按元素名称操作
- 每次操作回报 confirmed/unverified/refused/failed，支持 expect 复核与 DEVIATION 报告
- Stop/Pause 按钮、三色屏幕状态、密码值不读取、危险按键拦截与本地 127.0.0.1 绑定加令牌
- 提供 realtime 语音入口，语音在本机转文字；simple 命令无模型调用

## 适用场景

- 让已有的 AI 客户端操作没有 API 或 CLI 的 GUI 应用
- 自动化中需要登录、2FA 时由人完成单步后继续任务
- 在 macOS/Windows/Linux 桌面上按元素名称进行可靠点击与填表

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L35: Clawd Cursor is a free, open-source (MIT) MCP server. Your AI (Claude, Codex, Cursor, a local model, any MCP client
> L41: Clawd Cursor is not an AI agent. It has no model and no API key of its own: your AI makes every decision, and Clawd
> L122: - **MCP** (Model Context Protocol): the standard way to plug tools into an AI app. Clawd Cursor is the tool side; 

## 星数曲线

```mermaid
xychart-beta
    title "AmrDab/clawdcursor 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-12-05", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 406 --> 413
    line [407, 408, 409, 407, 408, 410, 411, 412, 412]
```

2026-11-22 407 → 2026-12-21 412（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c2241a1319fa` · [字段定义](../../DATASET.md)*
