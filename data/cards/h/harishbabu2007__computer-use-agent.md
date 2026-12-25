# harishbabu2007/computer-use-agent

⭐ 3 · Python · 推送 2026-12-16 · [GitHub](https://github.com/harishbabu2007/computer-use-agent) · 个人维护

**Windows 11 桌面自动化 CLI Agent：用真实 Chrome 代你操作电脑**

运行于 Windows 11 本机的 CLI 优先自主 Agent：通过 Windows UI Automation、pywinauto/pyautogui 看到并控制真实桌面，Playwright 附加到用户已有的 Google Chrome（扩展/CDP/启动三种连接模式）操作网页。模型调用走两个 Provider——FreeLLMAPI 本地 OpenAI 兼容网关与 Google Gemini——由能力感知路由与故障冷却切换。工具为类型化注册调用，v1 无 shell 与文件系统工具；会话持久化于 SQLite，破坏性操作需确认，提供全局急停热键与日志脱敏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 驱动真实 Chrome（扩展模式共享用户登录态），不使用 Playwright 内置浏览器
- FreeLLMAPI + Gemini 双 Provider，能力感知路由与故障回退
- 类型化工具集：桌面点击/输入/拖拽/窗口排布与应用启动，无 shell 工具
- SQLite 持久化会话，破坏性操作确认与全局急停热键

## 适用场景

- 让 Agent 用我自己的 Chrome 登录态完成网页批量操作（如整理邮件）
- 自动操作本地桌面应用与文件对话框
- 通过本地 OpenAI 兼容网关用免费上游模型跑自动化任务

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A CLI-first autonomous agent that runs on **your** Windows 11 machine. It sees
> L9: - **Two providers only**: FreeLLMAPI (an OpenAI-compatible gateway you can
> L12: - **Real execution**: pywinauto/UIA + pyautogui for the desktop, Playwright

## 星数曲线

```mermaid
xychart-beta
    title "harishbabu2007/computer-use-agent 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c6e8a173ba64` · [字段定义](../../DATASET.md)*
