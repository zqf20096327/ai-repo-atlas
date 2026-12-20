# AmrDab/clawdcursor

⭐ 412 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/AmrDab/clawdcursor) · [官网](https://clawdcursor.com) · 个人维护

**MCP 服务器：让 AI agent 安全操控 Windows/macOS/Linux 桌面**

一个 MIT 许可的本地 MCP 服务器，向任意 MCP 客户端（Claude、Codex、Cursor、本地模型）提供六个工具来操作真实桌面。按优先级依次使用浏览器页面、辅助功能树、OCR、截图四种方式读屏，并按元素名称执行点击与输入；每次操作后回读结果并报告 confirmed/unverified/refused/failed 状态。自身不含模型与 API key，所有决策由接入的 AI 做出。附带 Stop 按钮、暂停卡、密码值不读取、本地 127.0.0.1 绑定与令牌等安全机制。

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

- 六工具接口（accessibility/system/window/browser/computer/batch），90 个细粒度动作
- 按名称操作辅助功能树元素，截图为最后手段，每次操作回读验证
- 停顿卡机制：登录/2FA 等步骤交还用户后从中断处继续
- 密码值不读取、本地绑定+令牌、屏幕文本标记为不可信数据

## 适用场景

- 让 AI agent 代为完成只能通过 GUI 操作的桌面任务
- 语音口述指令让本机的 Claude Code/Codex 执行桌面操作
- 在无 API、无 CLI 的应用中自动化鼠标键盘流程

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L35: Clawd Cursor is a free, open-source (MIT) MCP server. Your AI (Claude, Codex, Cursor, a local model, any MCP client
> L41: Clawd Cursor has no model and no API key of its own: your AI makes every decision. Use it for the steps that only e
> L122: - **MCP** (Model Context Protocol): the standard way to plug tools into an AI app. Clawd Cursor is the tool side; 

## 星数曲线

```mermaid
xychart-beta
    title "AmrDab/clawdcursor 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-12-05", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 405 --> 413
    line [406, 407, 408, 409, 407, 408, 410, 411, 412, 412]
```

2026-11-21 406 → 2026-12-20 412（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `db961e9bf9d8` · [字段定义](../../DATASET.md)*
