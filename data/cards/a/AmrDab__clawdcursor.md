# AmrDab/clawdcursor

⭐ 412 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/AmrDab/clawdcursor) · [官网](https://clawdcursor.com) · 个人维护

**MCP 服务器：让 AI agent 通过屏幕安全操控桌面 GUI**

开源的本地 MCP 服务器，任何 MCP 客户端连接后获得六个工具，可对 Windows、macOS、Linux 的真实计算机进行 GUI 操作。读取屏幕按优先级依次为浏览器页面（经 Playwright/CDP）、无障碍树、OCR 文本识别，截图为最后手段；按元素名称执行动作并在每次操作后回报 confirmed/unverified/refused/failed 状态。自身不含模型、不需 API key；本地运行、绑定 127.0.0.1、需令牌，提供停止/暂停按钮、密码字段不读取、禁发锁定按键等保护，但无内置策略引擎。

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

- 六个 MCP 工具（accessibility/system/window/browser/computer/batch），默认紧凑模式共 90 个细粒度工具
- 按优先级读取屏幕：页面→无障碍树→OCR→截图，按元素名称而非坐标执行动作
- 每次动作后回报状态，支持 expect 参数的 DEVIATION 复检
- 本地运行、带令牌鉴权、Stop/Pause 控件与密码字段保护

## 适用场景

- 让 AI agent 完成 GUI 中没有 API 或 CLI 的操作步骤
- 自动化涉及登录、2FA 等需人工接管一步的桌面流程
- 多显示器环境下让 agent 在后台窗口操作而不抢占焦点

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: Clawd Cursor is a free, open-source (MIT) MCP server. Your AI (Claude, Codex, Cursor, a local model, any MCP client
> L32: Clawd Cursor has no model and no API key of its own: your AI makes every decision. Use it for the steps that only e
> L113: - **MCP** (Model Context Protocol): the standard way to plug tools into an AI app. Clawd Cursor is the tool side; 

## 星数曲线

```mermaid
xychart-beta
    title "AmrDab/clawdcursor 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-12-05", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 405 --> 413
    line [406, 407, 408, 409, 407, 408, 410, 411, 412]
```

2026-11-20 406 → 2026-12-19 412（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f12367f435ab` · [字段定义](../../DATASET.md)*
