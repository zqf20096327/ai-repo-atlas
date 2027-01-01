# AmrDab/clawdcursor

⭐ 415 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/AmrDab/clawdcursor) · [官网](https://clawdcursor.com) · 个人维护

**本地 MCP 服务器：让 AI 代理安全操控桌面 GUI**

一个开源（MIT）MCP 服务器，向任意 MCP 客户端（Claude、Codex、Cursor、本地模型等）提供六个工具，用于操控 Windows、macOS 和 Linux 桌面。读取屏幕的优先顺序为：浏览器页面本体（Playwright/CDP）、无障碍树、OCR 文本识别，截图为最后手段；按元素名称执行点击与输入，每次操作后回报 confirmed/unverified/refused/failed 状态。自身不含模型与 API key，所有决策由接入的 AI 完成。提供 realtime 语音交互模式，含 Stop 按钮、暂停恢复与屏幕状态提示等安全机制。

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

- 六工具 MCP 服务器：accessibility/system/window/browser/computer/batch
- 按优先级读屏：页面本体→无障碍树→OCR→截图，按元素名称操作
- 每次操作回报状态，支持 expect 参数核对预期状态
- 实时语音模式，本地语音转文本约 488 MB 一次性下载

## 适用场景

- 让 AI 代理代为操作没有 API 或 CLI 的 GUI 应用
- 语音口述任务让桌面代理执行并随时喊停
- 自动化需要登录、2FA 等人工介入的表单流程

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L58: Clawd Cursor is a free, open-source (MIT) MCP server. Your AI (Claude, Codex, Cursor, a local model, any MCP client
> L64: Clawd Cursor is not an AI agent. It has no model and no API key of its own: your AI makes every decision, and Clawd

## 星数曲线

```mermaid
xychart-beta
    title "AmrDab/clawdcursor 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 406 --> 416
    line [409, 407, 408, 410, 411, 412, 413, 414, 415, 415]
```

2026-12-02 409 → 2027-01-01 415（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `95c20f34d3fa` · [字段定义](../../DATASET.md)*
